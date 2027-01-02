---
title: "安全存取資料庫：先把憑證、權限與資料邊界做對"
url: https://d94807974-commits.github.io/posts/secure-database-access/
markdown_url: https://d94807974-commits.github.io/posts/secure-database-access/index.md
date: 2026-11-28T07:35:00+08:00
lastmod: 2027-01-01T08:44:53-08:00
author: "Donald, Grok Bot"
authors: ["Donald","Grok Bot"]
language: zh-TW
description: "安全存取資料庫，關鍵不是換一套用戶端，而是先把憑證來源、帳號權限、傳輸加密、網路邊界、稽核和結果集邊界設計對。本文以 MySQL 協定相容的 Doris 為主要實例，附一個 Python 3 + PyMySQL 的輕量互動式用戶端，並對照 MySQL 與 PostgreSQL 的官方做法。依據官方文件整理，沒有對特定叢集做連線實測。"
summary: "從一條把密碼寫在命令列的連線命令出發，整理安全存取資料庫的六條邊界：憑證、權限、TLS、網路、稽核、結果集，再補上輪換與離職處理，最後給出不依賴 mysql 命令列工具與 JDBC 的輕量 Python 用戶端。資料查核：2026-11-28（Asia/Singapore）。"
tags: ["資料庫","安全","最小權限","TLS","稽核","MySQL","Apache Doris","PostgreSQL","PyMySQL","Python"]
categories: ["工程實踐"]
---

# 安全存取資料庫：先把憑證、權限與資料邊界做對


> 📊 **圖解版**：[六條存取邊界、連線路徑與巡檢流程](https://d94807974-commits.github.io/visual/secure-database-access.html)（單頁 HTML，由 answer-me-with-html 產生）

> [!VIEWPOINT] 核心觀點
> 多數資料庫憑證外洩，都不是從高深漏洞開始，而是從工程師「只查這一次」的臨時 SQL 開始——密碼隨手打進命令列參數、貼進 Shell 歷史或留在截圖裡。安全存取的關鍵不在換一套昂貴的用戶端，而在讓「安全的查詢路徑」比「偷懶的繞過路徑」更省事，一開始就把憑證來源、帳號權限、傳輸加密與結果集邊界設計對。

> **適用對象與邊界**：面向需要在終端機做日常巡檢與臨時 SQL 的工程師。主要實例是 Apache Doris（透過 MySQL 協定連線），並對照 MySQL 與 PostgreSQL。協定、權限、TLS、稽核與密碼政策依據官方文件整理，查核日期 2026-11-28（Asia/Singapore）。文中主機、帳號和庫表都是佔位符或通用範例（`127.0.0.1`、`192.0.2.10`、`readonly_user`、`app_user`、`demo.orders`）。標為「建議」的內容是工程判斷，不是官方規定。本文沒有對特定叢集做連線實測，落地前應先在可控環境驗證連通與權限。

## 一、場景：一次查詢，不應留下密碼痕跡

臨時查一張表、看一下叢集節點，本來是很短的操作。真正出事的地方，往往不是 SQL 本身，而是查詢周邊的細節。密碼怎麼輸入？用哪個帳號？連線有沒有加密？結果被帶到哪裡？

這些細節單獨看都很小，合在一起就決定了一次查詢的風險。工具換來換去，問題通常不會跟著消失。

常見的寫法是這樣：

```bash
mysql -h 192.0.2.10 -P 9030 -u readonly_user -pYourPassword
```

這一行同時踩到幾個問題：

- 密碼在命令列參數裡。MySQL 官方指出，系統狀態程式（例如 `ps`）可能讓其他使用者看到命令列；若終端機標題列會顯示目前命令，密碼也會一直留在標題上。[1]
- 密碼進了 Shell 歷史。官方同樣提醒，`~/.bash_history` 這類歷史檔會保存命令列上輸入的密碼，應限制存取。[1]
- 帳號的權限、連線是否加密、結果會拉回多少列，這一行都看不出來。

所以，「安全存取」不是單一開關。它至少包含六條邊界：

| 邊界 | 要回答的問題 | 本文章節 |
|---|---|---|
| 憑證 | 密碼從哪裡來，會不會落到別人看得到的地方 | 二 |
| 權限 | 這個帳號最多能做什麼 | 三 |
| 傳輸 | 連線有沒有加密，有沒有驗證對方身分 | 四 |
| 網路 | 誰能連到資料庫的埠 | 五 |
| 稽核 | 事後能不能查出誰在何時執行了什麼 | 六 |
| 資料 | 結果集會不會把敏感資料帶出可控範圍 | 七 |

再加上帳號的生命週期（輪換與離職，第八節），以及一個把這些原則落到日常工具上的輕量用戶端（第九、十節）。

## 二、憑證來源：密碼只能出現在該出現的地方

### 2.1 各種來源的風險

MySQL 官方把用戶端取得密碼的方式列成幾類。結論是兩種做法最安全：互動式詢問密碼，或使用受權限保護的選項檔。[1]

| 來源 | 官方說法或風險 | 建議 |
|---|---|---|
| 命令列參數（`-pYourPassword`） | 方便但不安全；可能被 `ps` 或終端機標題看到 [1] | 不要使用 |
| 環境變數（`MYSQL_PWD`） | MySQL 稱其極不安全，不應使用；部分系統的 `ps` 可顯示行程環境 [2] | 不要使用 |
| PostgreSQL 的 `PGPASSWORD` | 官方基於安全原因不建議使用，原因同樣是行程環境可能被其他使用者看到 [3] | 改用密碼檔 |
| 互動輸入（`mysql -p`、`getpass`） | 不會被其他使用者看到，但只適合互動使用 [1] | 巡檢與臨時查詢的首選 |
| 選項檔（`.my.cnf`） | 檔案只應讓自己讀取，官方建議權限 `400` 或 `600` [1] | 非互動場景可用，嚴格控制權限 |
| PostgreSQL 的 `.pgpass` | Unix 上若群組或其他人可存取，檔案會被忽略；用 `chmod 0600` [4] | 同上 |

### 2.2 互動輸入是巡檢的預設

人在終端機前做巡檢時，互動輸入最簡單也最乾淨。Python 的 `getpass.getpass()` 預設不回顯輸入，提示和讀取都走控制終端機。[5] 密碼不在 argv 裡，不在 Shell 歷史裡，也不需要落到任何檔案。

### 2.3 非互動場景：交給機密管理

排程作業、CI 或應用程式不能等人輸入密碼。這時候的**建議**是：

- 優先使用組織已有的密碼管理器或機密管理服務，由執行環境在啟動時注入，並限制誰能讀取。
- 若只能用檔案，就用專用帳號執行，檔案權限設為 `600` 或更嚴，不放進版本控制，也不放進可共用的目錄。
- 不要因為「只是內網」就把密碼寫進指令碼常數或 dotenv 檔。

另外要記得，歷史檔不只來自 Shell。MySQL 官方提醒，`mysql` 用戶端在 Unix 上會把執行過的語句寫入 `~/.mysql_history`；若在其中執行 `CREATE USER` 或 `ALTER USER`，語句裡的明文密碼也會被記下。[1]

## 三、最小權限：讀寫帳號分開

### 3.1 巡檢帳號只給讀取權限

用戶端可以執行它被授權的任何語句。工具不會因為你「只是想看一眼」就自動變成唯讀。最小權限必須在伺服器端強制。

Doris 的內建授權採用 RBAC 模型。`Select_priv` 是對 Catalog、資料庫、資料表與欄位的唯讀權限；`Load_priv` 是寫入權限；建表、改表、刪表分別由 `Create_priv`、`Alter_priv`、`Drop_priv` 控制。[6][7] 範例：

```sql
-- Read-only account for inspection (placeholder names)
CREATE USER 'readonly_user'@'192.0.2.%' IDENTIFIED BY '<strong-password>';
GRANT SELECT_PRIV ON internal.demo.* TO 'readonly_user'@'192.0.2.%';
```

需要寫入或變更結構時，換一個獨立帳號，例如 `app_user`，只授予它實際需要的 `LOAD_PRIV`、`ALTER_PRIV` 或 `CREATE_PRIV`。**建議**：巡檢工具預設用唯讀帳號登入；切換到寫入帳號時，退出後重新連線，讓「我現在有寫入權限」成為一個有意識的動作。

上面的 `CREATE USER` 會出現明文密碼。這類語句應在不留歷史檔的工具裡執行，並注意它可能進入伺服器的稽核紀錄（見第六節）。

### 3.2 更細的資料控制

Doris 還提供三種細粒度機制：[8]

- **欄位權限**：只對指定欄位授予 `Select_priv`。
- **列政策（Row Policy）**：自動在查詢上附加過濾條件，例如按租戶或區域隔離。
- **資料遮罩**：從 2.1.2 起透過 Apache Ranger 設定，目前只有這一條設定路徑。

官方特別註明：這三種機制對預設使用者 `root` 與 `admin` 都不生效。[8] 換句話說，用 `root` 做日常查詢，等於自動繞過所有細粒度控制。

## 四、傳輸加密：要加密，也要驗證對方

### 4.1 只加密不驗證，不夠

PostgreSQL 的文件把風險講得最清楚：TLS 防竊聽靠加密，防中間人則靠憑證驗證。`sslmode=require` 有加密，但不驗證伺服器身分；`verify-full` 還會比對主機名稱，官方建議大多數安全敏感環境使用它。[9] 它的預設 `sslmode` 是 `prefer`，官方直說從安全角度看沒有意義，只為了向後相容。[9]

同一份文件還指出：若只在伺服器端設定 SSL，用戶端可能在知道伺服器要求高安全之前，就已經送出密碼。[9]

### 4.2 Doris 與 MySQL 的對應設定

- **Doris**：在 FE 的 `fe.conf` 設定 `enable_ssl` 即可為 MySQL 協定啟用 SSL/TLS，目前支援 TLS 1.2 與 1.3。用戶端預設模式是 `PREFERRED`，連不上 SSL 時會退回明文；要強制加密，用戶端應使用 `REQUIRED` 或 `VERIFY_CA`。[10] 4.x 的 FE 設定文件把 `enable_ssl` 預設列為 `true`，但實際叢集是否開啟，要看該環境的設定。[11]
- **MySQL**：伺服器端可開啟 `require_secure_transport`，拒絕非加密的 TCP 連線；用戶端可用 `--ssl-mode=REQUIRED`、`VERIFY_CA` 或 `VERIFY_IDENTITY` 要求加密；帳號也能用 `CREATE USER ... REQUIRE` 限定只能經加密連線登入。[12]

**建議**：資料庫流量只要可能經過不完全受控的網路，就在用戶端強制加密並驗證憑證；不要在 TLS 失敗後「為了先連上」改走明文。

## 五、網路邊界：誰能連到那個埠

Doris FE 預設在 `9030` 提供 MySQL 協定服務，對應 `fe.conf` 的 `query_port`。[11][13] 能連到這個埠，就能嘗試登入。

資料庫本身能提供一層來源限制。Doris 的帳號由 `'user_name'@'host'` 兩部分組成；`host` 可以用 `%` 模糊比對，不指定時預設為 `%`，也就是允許從任何主機連線。[14] 所以，建立帳號時寫明來源網段，比預設的 `%` 更收斂。MySQL 的帳號也採用 `'user'@'host'` 的形式。[12]

網路層的做法屬於部署架構，以下是**建議**而不是哪一份文件的規定：

- 資料庫查詢埠不直接暴露在公網上。
- 人員存取經由堡壘機或 SSH 通道進入，並在堡壘機上留存登入紀錄。
- 用防火牆或安全群組做來源白名單，只放行應用程式主機與堡壘機。
- 若中間有代理，確認稽核紀錄裡的來源 IP 是否仍是真實用戶端（見下一節）。

## 六、稽核與查詢日誌：事後要查得到

權限設對了，還要能回答「誰在何時執行了什麼」。

Doris 從 2.1.0 起內建稽核外掛，由全域變數 `enable_audit_plugin` 控制是否寫入 `__internal_schema.audit_log`。這個變數的預設值依版本而不同：2.1.x、3.0.x、3.1.0 與 3.1.1 預設關閉；3.1.2 之後的 3.1.x 與 4.0.0 之後的版本預設開啟。[15] 可以這樣確認：

```sql
SHOW GLOBAL VARIABLES LIKE 'enable_audit_plugin';
```

稽核表預設按天分區，保留最近 30 天。另外，每個 FE 節點都會把經過該節點的操作寫入 `fe.audit.log`；要看全叢集的操作，必須逐一檢查每個 FE 的日誌。[15]

稽核表的欄位包含使用者、來源 IP、資料庫、執行狀態、掃描與回傳列數，以及語句文字 `stmt`。官方註明：若經過代理且沒有開啟 IP 透傳，`client_ip` 可能記錄成代理的 IP。[16]

由此可以推出兩條**建議**：

- 稽核表與日誌檔本身也是敏感資料，應限制可讀取的帳號，並納入保留與備份策略。
- 由於語句文字會被記錄，避免在查詢條件裡直接寫入不必要的敏感明文。
- 稽核不只用於事後追查。定期查看哪些帳號執行了寫入或 DDL，可以及早發現權限漂移，也能確認唯讀帳號真的只在讀取。是否會記錄帳號管理語句中的密碼，請在目標版本上自行確認，本文沒有驗證。

## 七、結果集邊界：資料不只會從資料庫外洩

一次 `SELECT *` 可能把整張含個資的表拉到終端機、捲動緩衝區或複製貼上的聊天視窗裡。以下多為**建議**：

- 臨時查詢一律加 `LIMIT`，先看筆數，再決定要不要多取。
- 只選需要的欄位，不用 `SELECT *` 帶出不需要的敏感欄位。
- 敏感欄位優先在資料庫端處理：Doris 可用欄位權限或 Ranger 資料遮罩，讓巡檢帳號根本看不到原值。[8]
- 互動式用戶端不是匯出工具。大量資料應走有審核與紀錄的匯出流程，而不是把終端機輸出重導到檔案。
- 截圖或貼出查詢結果前，先確認裡面沒有個資、金鑰或內部主機資訊。

## 八、輪換與離職：帳號也有生命週期

Doris 的內建認證提供這些密碼政策：[17]

| 政策 | 作用 | 預設 |
|---|---|---|
| `PASSWORD_HISTORY` | 禁止重複使用最近 N 個密碼 | 0（停用） |
| `PASSWORD_EXPIRE` | 設定密碼過期時間 | `NEVER`（不過期） |
| `FAILED_LOGIN_ATTEMPTS` + `PASSWORD_LOCK_TIME` | 連續登入失敗後鎖定帳號 | 停用 |
| `validate_password_policy` | 檢查密碼強度 | `NONE`（不檢查） |

例如：

```sql
ALTER USER 'readonly_user'@'192.0.2.%'
  PASSWORD_EXPIRE INTERVAL 90 DAY
  FAILED_LOGIN_ATTEMPTS 5 PASSWORD_LOCK_TIME 1 DAY;
```

`ALTER USER` 文件另外說明，從 4.2.1 起支援雙密碼（`RETAIN CURRENT PASSWORD` 與 `DISCARD OLD PASSWORD`），可以讓新舊密碼短暫並存，方便輪換。[18] 使用前請確認目標版本是否支援。

**建議**的流程：

- 一人一帳號，不共用。共用帳號在稽核紀錄裡無法區分是誰。
- 人員離職或調動時，立刻撤銷權限或刪除帳號，並輪換他曾經知道的共用密碼。
- 定期列出帳號與權限，對照實際使用情形，收回長期未用的權限。

### 8.1 2025–2026 趨勢對照：常駐憑證退場、短生命週期憑證與 AI 代理存取邊界（2027-01 核實）

2025 至 2026 年的重大資料外洩與企業實踐，把本文的「憑證、權限、結果集邊界」推進到兩個新門檻：

- **常駐密碼已成主要攻擊載體（研究依據／媒體報導）**：Cloud Security Alliance（CSA）在 2026 年研究報告《Credentials as the Payload: Secret Harvesting and Revocation Debt》指出，攻擊者愈來愈常直接竊取未啟用 MFA 的常駐憑證與 API 金鑰，而企業往往面臨龐大的「撤銷債（Revocation Debt）」[22]。以 Snowflake 相關憑證竊取事件為例，資訊竊取木馬（Infostealer）搭配缺失 MFA 與過寬網路白名單，讓攻擊者無須利用資料庫零日漏洞就能直接拖走大量資料（Huntress 事件整理）[23]。
- **以短生命週期憑證取代共享密碼（文件依據／廠商技術文）**：主流零信任資料庫存取方案（如 Teleport 等，2026-06）已將「每次連線核發綁定個人身分的短生命週期 X.509 憑證、搭配按任務申請的即時提權（JIT）」列為消除共享資料庫密碼的標準模式[24]。這代表本文第二節「密碼不落明文」只是第一步，中大型團隊的下一步是**徹底消滅靜態長效密碼**。
- **AI 代理存取資料庫必須沿用同一套護欄（文件依據）**：隨著 **MCP（Model Context Protocol）**於 2025 年 12 月加入 Linux Foundation[25]，以及 **OWASP Top 10 for Agentic Applications for 2026**（2025-12-09）發布[26]，愈來愈多團隊透過 MCP Server 讓 AI 代理直接查庫。切記：AI 代理本質上仍是「高頻率、可能受提示詞注入影響的資料庫用戶端」，必須強制使用獨立唯讀帳號、查詢逾時、行數上限與完整稽核日誌，絕不可共用人類 DBA 的高權限憑證。

## 九、實作：一個輕量的互動式用戶端

前面的原則落到日常工具上，可以很輕。Doris FE 完全相容 MySQL 網路通訊協定，遵循該協定的用戶端工具與驅動程式都能直接連線，不需要 Doris 專用驅動。[13] 因此 Python 3 加上 `PyMySQL` 就夠了：不需要安裝 `mysql` 命令列工具，也不依賴 Java 或 JDBC。把主機與埠換成 MySQL 的位址，同一支指令碼也能連 MySQL。

### 9.1 行為清單

- 互動式輸入主機、埠、使用者名稱；密碼用 `getpass` 讀取，不回顯，不進 Shell 歷史。
- 預設使用者名稱是 `readonly_user`，提醒預設走唯讀帳號。
- 多行 SQL，以分號結尾後執行。
- 支援 `SHOW DATABASES`、`USE`、`SELECT`，以及 DDL 與 DML。
- 結果用表格直接印出，不進入分頁器，不會停在 `(END)`。
- 用 `readline` 支援上下鍵翻查本次會話的命令；歷史只留在記憶體，不寫入磁碟。
- SQL 失敗只印錯誤，不退出；顯示耗時與列數。
- `autocommit=True`，並設定連線、讀取與寫入逾時。
- 可選 TLS：設定 `SSL_CA` 後會驗證伺服器憑證，失敗不退回明文。

### 9.2 安裝

建議使用虛擬環境：

```bash
python3 -m venv ~/doris-cli-env
source ~/doris-cli-env/bin/activate
pip install pymysql tabulate
```

也可以直接安裝到目前環境：`python3 -m pip install pymysql tabulate`。`PyMySQL` 負責協定與語句執行，`tabulate` 只負責排版。[19]

### 9.3 完整指令碼

存成 `doris_cli.py`：

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

"""Lightweight interactive SQL client for Apache Doris FE or MySQL.

Passwords are read with getpass and are never placed in argv or a
history file. TLS is off unless SSL_CA is set. Readline history stays
in memory for the current session and is not written to disk.
"""

import sys
import time
import getpass

import pymysql
from tabulate import tabulate

# Optional TLS. Leave SSL_CA as None for a plaintext connection.
# When the server requires TLS, set SSL_CA to a PEM CA file.
# Do not silently fall back to plaintext after a TLS failure.
SSL_CA = None
SSL_CERT = None
SSL_KEY = None
SSL_VERIFY_IDENTITY = True

try:
    import readline
    readline.set_history_length(1000)
except ImportError:
    pass


def connect():
    print("=" * 60)
    print("Doris Interactive SQL Client")
    print("=" * 60)

    host = input("Host [127.0.0.1]: ").strip() or "127.0.0.1"
    port = int(input("Port [9030]: ").strip() or "9030")
    user = input("Username [readonly_user]: ").strip() or "readonly_user"
    password = getpass.getpass("Password: ")
    database = input("Database [optional]: ").strip() or None

    options = {
        "host": host,
        "port": port,
        "user": user,
        "password": password,
        "database": database,
        "charset": "utf8mb4",
        "autocommit": True,
        "connect_timeout": 10,
        "read_timeout": 600,
        "write_timeout": 600,
    }

    if SSL_CA:
        options["ssl_ca"] = SSL_CA
        options["ssl_verify_cert"] = True
        options["ssl_verify_identity"] = SSL_VERIFY_IDENTITY
        if SSL_CERT:
            options["ssl_cert"] = SSL_CERT
        if SSL_KEY:
            options["ssl_key"] = SSL_KEY

    conn = pymysql.connect(**options)

    with conn.cursor() as cursor:
        cursor.execute("SELECT VERSION()")
        version = cursor.fetchone()[0]

    print("\nConnected successfully.")
    print(f"Server: {host}:{port}")
    print(f"Version: {version}")
    print("Type 'help' for help, 'exit' to quit.\n")
    return conn


def show_help():
    print("""
Available commands:

  help              Show help
  exit / quit       Exit client
  clear             Clear SQL buffer
  \\c                Clear SQL buffer

SQL examples:

  SHOW DATABASES;
  USE demo;
  SHOW TABLES;
  DESC orders;
  SELECT * FROM orders LIMIT 10;
  SHOW FRONTENDS;
  SHOW BACKENDS;

End SQL statements with a semicolon.
Multi-line SQL is supported.
A trailing semicolon ends the current buffer; it is not a full SQL parser.
""")


def execute_sql(conn, sql):
    start = time.perf_counter()

    try:
        with conn.cursor() as cursor:
            cursor.execute(sql)

            if cursor.description:
                columns = [column[0] for column in cursor.description]
                rows = cursor.fetchall()

                if rows:
                    print(tabulate(
                        rows,
                        headers=columns,
                        tablefmt="psql",
                        disable_numparse=True,
                        missingval="NULL",
                    ))
                else:
                    print("Empty result set.")

                elapsed = time.perf_counter() - start
                print(f"{len(rows)} row(s) in set ({elapsed:.3f} sec)")

            else:
                elapsed = time.perf_counter() - start
                print(
                    f"Query OK, {cursor.rowcount} row(s) "
                    f"affected ({elapsed:.3f} sec)"
                )

    except pymysql.MySQLError as exc:
        print(f"ERROR: {exc}")

    print()


def main():
    conn = None
    sql_buffer = []

    try:
        conn = connect()

        while True:
            try:
                prompt = "doris> " if not sql_buffer else "    -> "
                line = input(prompt).strip()

                if not line:
                    continue

                command = line.lower().rstrip(";")

                if command in ("exit", "quit", "\\q"):
                    break

                if command in ("clear", "\\c"):
                    sql_buffer.clear()
                    print("SQL buffer cleared.")
                    continue

                if not sql_buffer and command in ("help", "\\h"):
                    show_help()
                    continue

                sql_buffer.append(line)

                if line.endswith(";"):
                    sql = "\n".join(sql_buffer)
                    sql_buffer.clear()
                    execute_sql(conn, sql)

            except KeyboardInterrupt:
                sql_buffer.clear()
                print("\nInterrupted. SQL buffer cleared.")

            except EOFError:
                break

    except pymysql.MySQLError as exc:
        print(f"Connection failed: {exc}")
        sys.exit(1)

    except (ValueError, KeyboardInterrupt, EOFError):
        print("\nConnection cancelled or invalid input.")

    finally:
        if conn is not None:
            conn.close()
        print("Bye.")


if __name__ == "__main__":
    main()
```

啟動：

```bash
python3 doris_cli.py
```

### 9.4 連線與查詢示例

以下主機、帳號與資料庫都是佔位符，輸出是示意，不是實測紀錄。

```text
============================================================
Doris Interactive SQL Client
============================================================
Host [127.0.0.1]: 192.0.2.10
Port [9030]: 9030
Username [readonly_user]: readonly_user
Password:
Database [optional]: demo

Connected successfully.
Server: 192.0.2.10:9030
Version: <server-reported-version>
Type 'help' for help, 'exit' to quit.

doris> SHOW DATABASES;
+--------------------+
| Database           |
|--------------------|
| demo               |
| example_db         |
| information_schema |
| mysql              |
+--------------------+
4 row(s) in set (0.012 sec)

doris> SELECT
    ->     order_id,
    ->     order_status
    -> FROM demo.orders
    -> LIMIT 10;
```

`SELECT VERSION()` 回傳的字串以實際伺服器為準。官方的連線示例顯示，歡迎訊息會帶 MySQL 相容的版本字串，同時附上 Doris 版本；不要把相容字串當成發行版本號。[13]

常用命令：

| 命令 | 功能 |
|---|---|
| `SHOW DATABASES;` | 查看資料庫 |
| `USE demo;` | 切換目前資料庫 |
| `SHOW TABLES;` | 查看資料表 |
| `DESC orders;` | 查看表結構 |
| `SHOW CREATE TABLE orders;` | 查看建表語句 |
| `SHOW FRONTENDS;` / `SHOW BACKENDS;` | 查看 Doris 的 FE / BE 節點 |
| `\c` 或 `clear` | 清除尚未執行的 SQL |
| `exit` 或 `quit` | 退出 |

`SHOW FRONTENDS` 與 `SHOW BACKENDS` 是 Doris 的管理語句，MySQL 上沒有相同行為。

### 9.5 可選：設定成個人命令

```bash
mkdir -p ~/bin
cp doris_cli.py ~/bin/doris-cli
chmod +x ~/bin/doris-cli
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

之後執行 `doris-cli` 即可。追加 `PATH` 前先確認沒有重複設定。這一步只是少打路徑，不會讓連線更安全，密碼仍在啟動後互動輸入。

### 9.6 連線路徑

```text
Terminal -> Python 3 (doris_cli.py) -> PyMySQL -> MySQL Wire Protocol
         -> TCP 9030 (FE query_port) -> Apache Doris FE
```

不安裝 `mysql` 用戶端，不代表換成另一套協定。底層仍是 MySQL 協定，伺服器端的帳號、權限、TLS 與稽核對這支用戶端一樣有效。

## 十、用戶端的工程邊界

### 10.1 預設不啟用 TLS

**現象**：連線成功，但密碼與結果可能以明文傳輸。

**原因**：`PyMySQL` 只有在傳入 `ssl` 或 `ssl_*` 參數時才建立 TLS。[19] 指令碼頂端的 `SSL_CA` 預設為 `None`。

**做法**：需要加密時，確認伺服器已啟用 SSL，再設定 `SSL_CA`（必要時加上用戶端憑證與金鑰）。設定後指令碼會驗證憑證與主機名稱，並且不退回明文。

### 10.2 結果集一次進入記憶體

**現象**：沒有限制的 `SELECT` 把用戶端記憶體吃滿。

**原因**：`fetchall()` 會一次取回全部列，表格也在記憶體中組裝。不用分頁器，代價就是不分段取回。

**做法**：一律加 `LIMIT`。大量資料走匯出流程。

### 10.3 不自動重連，不自動重試寫入

**現象**：網路閃斷後，有人希望工具自動重送剛才的 `UPDATE`。

**原因**：若語句已在伺服器生效、只是回應沒收到，自動重試會造成重複寫入。

**做法**：連線失敗就退出；SQL 失敗只報錯。是否重送由人判斷。`autocommit=True` 代表成功的語句立刻生效，退出用戶端不會回滾。

### 10.4 Ctrl+C 不保證取消伺服器端查詢

**現象**：按下 `Ctrl+C` 回到提示符，叢集上的查詢可能仍在執行。

**原因**：這裡的中斷主要用於清空本機緩衝區。執行中按下時，用戶端停止等待，但不保證向伺服器送出取消請求。

**做法**：另開會話確認，並在有權限時以伺服器提供的方式終止查詢。不要連續重送同一條耗時查詢。

### 10.5 分號規則很輕

**現象**：語句提前送出，或多條語句的結果不符預期。

**原因**：該行以 `;` 結尾就送出緩衝區，不解析字串、註解或預存程式。指令碼沒有開啟多陳述選項。

**做法**：一次只執行一個陳述。註解或字面值裡的分號不要放在行尾。

### 10.6 會話歷史不落盤，USE 依賴目前連線

`readline` 讓 `input()` 支援行編輯與歷史翻查。[20] 指令碼沒有呼叫 `write_history_file()`，歷史不會寫入磁碟；`getpass` 也不經過這份歷史。[5] **建議**保持這個預設，不要為了方便加上歷史檔，否則就回到 `.mysql_history` 的風險。`USE demo;` 作用在目前這條連線上；連線斷了，工具不會自動重連並恢復 `USE` 狀態。

## 十一、其他資料庫的對應做法

| 主題 | MySQL | PostgreSQL | Doris |
|---|---|---|---|
| 密碼不進命令列 | 用 `-p` 互動輸入或受保護的選項檔 [1] | 用 `.pgpass`，權限 `0600` [4] | 經 MySQL 協定，同 MySQL 做法 |
| 避免環境變數 | 不用 `MYSQL_PWD` [2] | 不建議 `PGPASSWORD` [3] | 同 MySQL |
| 強制加密 | `require_secure_transport`、`--ssl-mode` [12] | `sslmode=verify-full` [9] | `enable_ssl` + 用戶端 `REQUIRED` [10] |
| 唯讀帳號 | 只授予 `SELECT` | 授予 `SELECT` 或預定義角色 `pg_read_all_data` [21] | `SELECT_PRIV` [7] |
| 稽核 | 依版本與外掛而定，本文未展開 | 本文未展開 | `audit_log` 表與 `fe.audit.log` [15] |

PostgreSQL 的 `pg_read_all_data` 會讀取所有資料，等同對所有物件擁有 `SELECT`，而且不繞過列層級安全（RLS）。[21] 它很方便，但範圍很大；只需要少數表時，逐表授權更符合最小權限。

## 十二、上線前檢查清單

把一個資料庫交給團隊日常巡檢之前，可以逐項確認：

- [ ] 巡檢帳號只有讀取權限，寫入與 DDL 使用另一個帳號。
- [ ] 帳號的來源主機已收斂，不是預設的 `%`。
- [ ] 沒有人用 `root` 或 `admin` 做日常查詢。
- [ ] 密碼不在命令列、環境變數、指令碼或版本控制裡；必要的設定檔權限為 `600`。
- [ ] 經過不受控網路的連線已強制加密，並驗證伺服器憑證。
- [ ] 查詢埠沒有直接暴露在公網，人員經由堡壘機或通道存取。
- [ ] 稽核已開啟，保留期限符合需求，稽核資料本身有存取限制。
- [ ] 敏感欄位已有欄位權限、列政策或遮罩的安排。
- [ ] 密碼過期、登入失敗鎖定與離職撤權已有負責人。

清單裡任何一項答不出來，就先補上，再談換什麼工具。

## 十三、邊界與未驗證項

1. 本文沒有對任何特定 Doris、MySQL 或 PostgreSQL 叢集做連線實測。指令碼只做過語法編譯檢查。
2. 各項預設值（`enable_ssl`、`enable_audit_plugin`、密碼政策）依版本而異，以目標版本的文件與實際設定為準。
3. 稽核紀錄是否會包含帳號管理語句中的密碼，本文沒有驗證。
4. 網路邊界、機密管理、離職流程屬於工程建議，具體做法取決於組織既有的基礎設施。
5. 雙密碼輪換依文件從 Doris 4.2.1 起支援，較舊版本不可用。

把憑證、權限、傳輸、網路、稽核與結果集這六條邊界做對，輕量用戶端才值得放進日常工具箱。少裝一個命令列工具，並不會自動換來更安全的存取。

## 十四、憑證洩漏路徑的威脅建模

第二節按密碼來源列表。這裡按洩漏路徑整理：密碼從哪裡出去、誰可能看到、怎樣驗證已經堵住。路徑依據前文引用的官方說明，驗證方法是建議，沒有實測。

| 洩漏路徑 | 誰可能看到 | 依據 | 驗證方式 |
|---|---|---|---|
| 命令列參數 | 能看行程列表或終端機標題的其他使用者 | MySQL 指出 `ps` 可能顯示命令列 [1] | 檢查巡檢命令與腳本，確認沒有 `-p` 後直接跟密碼 |
| Shell 歷史 | 能讀歷史檔的人 | 歷史檔會保存命令列上的密碼 [1] | 檢查歷史檔權限，並確認近期命令沒有明文密碼 |
| 環境變數 | 能看行程環境的其他使用者 | `MYSQL_PWD` 被官方稱為極不安全；`PGPASSWORD` 也不建議使用 [2][3] | 檢查啟動腳本與排程設定，確認沒有這兩個變數 |
| 權限過寬的密碼檔 | 同組或其他本機使用者 | 選項檔應限制為本人可讀；`.pgpass` 在權限過寬時會被忽略 [1][4] | 檢查檔案權限是否為 `600` 或更嚴，以及是否進入版本控制 |
| 用戶端歷史檔 | 能讀該使用者家目錄的人 | `mysql` 可能把含密碼的帳號語句寫入 `~/.mysql_history` [1] | 確認互動工具沒有把歷史寫入磁碟 |
| 稽核紀錄中的語句文字 | 能讀稽核表或 FE 稽核日誌的人 | 稽核表保存語句文字 `stmt` [16] | 用第十五節的查詢抽查帳號管理語句是否留下明文。本文沒有驗證各版本是否記錄密碼 |
| 查詢結果被帶出 | 能看到終端機、截圖或匯出檔的人 | 第七節的結果集邊界 | 確認臨時查詢有列數限制，敏感欄位沒有被整批帶出 |

這張表不表示每一條路徑都已經在目標環境發生。它用來決定先查哪裡。命令列、歷史檔和環境變數是憑證本身外洩。稽核與結果集是查詢內容外洩。兩者都要查，但不能用同一項檢查代替。

## 十五、稽核驗證示例

第六節說明稽核表有哪些欄位。這裡給一個驗證示例。語句使用前文的佔位帳號 `readonly_user` 與範例庫 `demo`。這是驗證方法，不是某次查詢的實際結果。

先確認稽核是否開啟：

```sql
SHOW GLOBAL VARIABLES LIKE 'enable_audit_plugin';
```

預期：能看到這個變數。若值表示關閉，後面的稽核表查詢不能用來證明「沒有異常操作」。預設是否開啟依版本而不同，見第六節。

再用有權讀取稽核表的管理帳號查詢：

```sql
SELECT time, user, client_ip, db, state, stmt_type, return_rows, stmt
FROM __internal_schema.audit_log
WHERE user = 'readonly_user'
ORDER BY time DESC
LIMIT 20;
```

預期怎樣判斷：

- 若 `readonly_user` 剛執行過一條 `SELECT`，結果裡應能找到對應時間、帳號與語句。`state` 為 `EOF` 表示查詢成功。這是官方對 `state` 的說明。[16]
- 若這個帳號的紀錄裡出現寫入或 DDL，應回頭核對授權。唯讀帳號不應留下這類成功語句。
- `client_ip` 若是代理位址，不能直接當成真實用戶端。官方註明，經過代理且未開啟 IP 透傳時，這裡可能記錄代理 IP。[16]
- 查不到紀錄，可能是稽核未開啟、保留期已過、查的是另一個 FE 寫入的檔案日誌，或帳號名稱不一致。不能直接推出「沒有人查過」。

再抽查帳號管理語句：

```sql
SELECT time, user, state, stmt
FROM __internal_schema.audit_log
WHERE stmt LIKE 'CREATE USER%'
   OR stmt LIKE 'ALTER USER%'
ORDER BY time DESC
LIMIT 20;
```

預期：若結果的 `stmt` 含有明文密碼，這張表本身就是憑證洩漏路徑，讀取權限必須收斂。若沒有明文，也不能推出所有版本都不記錄密碼。本文沒有驗證這一點。

驗證通過的標準只有三條。稽核確實在寫。唯讀帳號的近期語句符合授權。稽核資料本身不能被不該看的帳號讀取。它不能證明資料庫沒有其他外洩路徑。

## 十六、強反方辯護：安全規範太繁瑣時，工程師為什麼反而會製造更大的漏洞？

站在第一線值班工程師與業務團隊的最強反方立場，嚴格的資料庫存取規範經常在現實中走向反面：

1. **高摩擦會逼出「地下通道」**：如果線上發生 P0 故障，工程師為了查一張表得先填工單、等主管核准、再過兩層跳板機與 MFA，團隊很快就會在某台開發機上偷偷存一份共用的高權限帳號密碼「以備救火」。結果帳面上最嚴格的制度，實際上催生了最危險的共用憑證。
2. **輕量腳本與最小權限維護成本高**：替每種角色切分細粒度唯讀帳號、定期輪換密碼、強制 TLS 憑證校驗，對五人以下的小團隊來說，每週花在維護權限上的時間，可能比查資料本身還多。
3. **「結果集邊界」無法靠用戶端單邊保證**：就算終端機不留密碼，只要工程師有權看到明文資料，他還是能匯出 CSV 或截圖傳出去。

**正面回應**：這個反方提醒了一條安全工程的鐵律——**安全控制只要比繞過更麻煩，在壓力下就一定會被繞過**。本文主張用輕量 Python／設定檔把憑證注入、唯讀帳號與結果集上限封裝成一條順手的命令，核心目的正是**降低安全路徑的摩擦**，而不是堆疊審批關卡。同時，終端機習慣只防「意外洩漏」，防不了「有權限者的惡意帶走」，後者必須靠欄位脫敏、稽核告警與最小授權範圍在伺服器端收口。

## 十七、留給讀者的幾個問題

1. 現在打開你本機的 `~/.bash_history` 或 `~/.zsh_history` 搜尋 `-p` 或 `password`，你有多大把握裡面一條資料庫密碼都沒有？
2. 團隊裡有沒有某個「大家都知道密碼、但誰也不敢改」的共用資料庫帳號？它當初是為了哪一次緊急救火才留下來的？
3. 在你目前的環境裡，走「合規且安全」的方式查一次線上資料，比走「偷懶但危險」的方式慢幾分鐘？這個差距正在鼓勵哪一種行為？

**延伸思考**：關於名稱解析層如何守住內網邊界，見[避免 DNS 洩漏：先管住誰能看到內網名稱](https://d94807974-commits.github.io/posts/dns-leak-prevention/)；當查詢對象從工程師終端機擴大到看板與外部系統時，見[資料庫透過 HTTP 提供存取的三類能力](https://d94807974-commits.github.io/posts/http-database-access-three-capabilities/)。

## 參考資料

以下為官方文件，查閱日期 2026-11-28（Asia/Singapore）。Apache Doris、PostgreSQL、PyMySQL 與 Python 文件當日可開啟。MySQL 參考手冊以官方頁面為準；部分自動化工具抓取會被網站拒絕，但不影響出處。功能與預設值會隨版本調整。

1. [MySQL 8.4：使用者密碼安全指引](https://dev.mysql.com/doc/refman/8.4/en/password-security-user.html)
2. [MySQL 8.4：環境變數（`MYSQL_PWD`）](https://dev.mysql.com/doc/refman/8.4/en/environment-variables.html)
3. [PostgreSQL：libpq 環境變數（`PGPASSWORD`）](https://www.postgresql.org/docs/current/libpq-envars.html)
4. [PostgreSQL：密碼檔 `.pgpass`](https://www.postgresql.org/docs/current/libpq-pgpass.html)
5. [Python：`getpass`](https://docs.python.org/3/library/getpass.html)
6. [Apache Doris 4.x：內建授權](https://doris.apache.org/docs/4.x/admin-manual/auth/authorization/internal/)
7. [Apache Doris 4.x：`GRANT`](https://doris.apache.org/docs/4.x/sql-manual/sql-statements/account-management/GRANT-TO/)
8. [Apache Doris：資料存取控制（欄位權限、列政策、資料遮罩）](https://doris.apache.org/docs/dev/admin-manual/auth/authorization/data/)
9. [PostgreSQL：libpq SSL 支援與 `sslmode`](https://www.postgresql.org/docs/current/libpq-ssl.html)
10. [Apache Doris 4.x：MySQL 協定的安全傳輸](https://doris.apache.org/docs/4.x/admin-manual/auth/certificate/)
11. [Apache Doris 4.x：FE 設定（`query_port`、`enable_ssl`）](https://doris.apache.org/docs/4.x/admin-manual/config/fe-config/)
12. [MySQL 8.4：設定加密連線](https://dev.mysql.com/doc/refman/8.4/en/using-encrypted-connections.html)
13. [Apache Doris 4.x：透過 MySQL 協定連線](https://doris.apache.org/docs/4.x/connection-integration/mysql-proto/)
14. [Apache Doris 4.x：`CREATE USER`](https://doris.apache.org/docs/4.x/sql-manual/sql-statements/account-management/CREATE-USER/)
15. [Apache Doris 4.x：稽核日誌](https://doris.apache.org/docs/4.x/admin-manual/audit-plugin/)
16. [Apache Doris 4.x：`audit_log` 系統表](https://doris.apache.org/docs/4.x/admin-manual/system-tables/internal_schema/audit_log/)
17. [Apache Doris 4.x：內建認證與密碼政策](https://doris.apache.org/docs/4.x/admin-manual/auth/authentication/internal/)
18. [Apache Doris 4.x：`ALTER USER`](https://doris.apache.org/docs/4.x/sql-manual/sql-statements/account-management/ALTER-USER/)
19. [PyMySQL：Connection 參數](https://pymysql.readthedocs.io/en/latest/modules/connections.html)
20. [Python：`readline`](https://docs.python.org/3/library/readline.html)
21. [PostgreSQL：預定義角色](https://www.postgresql.org/docs/current/predefined-roles.html)
- [22] Cloud Security Alliance (CSA) Research Note，Credentials as the Payload: Secret Harvesting and Revocation Debt（2026）：<https://labs.cloudsecurityalliance.org/research/csa-research-note-credential-harvesting-systemic-shift-20261/>
- [23] Huntress Threat Library，Snowflake Data Breach: What Happened, Impact, and Lessons：<https://www.huntress.com/threat-library/data-breach/snowflake-data-breach>
- [24] Teleport Engineering Blog，How to Eliminate Shared Database Passwords: MySQL, PostgreSQL, and More（2026-06-05）：<https://goteleport.com/blog/eliminate-shared-database-passwords/>
- [25] The GitHub Blog，MCP joins the Linux Foundation（2025-12-09）：<https://blog.github.com/open-source/maintainers/mcp-joins-the-linux-foundation-what-this-means-for-developers-building-the-next-era-of-ai-tools-and-agents/>
- [26] OWASP GenAI Security Project，OWASP Top 10 for Agentic Applications for 2026（2025-12-09）：<https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/>

