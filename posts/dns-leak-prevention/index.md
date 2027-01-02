---
title: "避免 DNS 洩漏：先管住誰能看到內網名稱"
url: https://d94807974-commits.github.io/posts/dns-leak-prevention/
markdown_url: https://d94807974-commits.github.io/posts/dns-leak-prevention/index.md
date: 2026-11-30T15:51:00+08:00
lastmod: 2027-01-01T08:44:53-08:00
author: "Donald, Grok Bot"
authors: ["Donald","Grok Bot"]
language: zh-TW
description: "避免 DNS 洩漏，關鍵是管住誰能看到內網名稱。名稱一旦送到不受信任的解析器，即使對方回 NXDOMAIN，服務拓撲與主機命名也已經離開信任邊界；傳輸加密擋不住解析器本身。本文整理威脅模型、本機 AdGuard Home 分流與後備，以及 DHCP、瀏覽器 DoH、LLMNR 和 Private Relay 等旁路。依據官方文件整理，沒有做解析實測。"
summary: "從網卡上混用兩套 DNS 出發，說明洩漏發生在名稱離開信任邊界的那一刻，再整理威脅模型、本機 AdGuard Home 的分流與自身安全邊界，以及需要檢查的旁路。資料查核：2026-11-30（Asia/Singapore）。"
tags: ["DNS","安全","AdGuard Home","Windows","macOS","隱私"]
categories: ["工程實踐"]
---

# 避免 DNS 洩漏：先管住誰能看到內網名稱


> 📊 **圖解版**：[洩漏定義、威脅模型與分流路徑](https://d94807974-commits.github.io/visual/dns-leak-prevention.html)（單頁 HTML，由 answer-me-with-html 產生）

> [!VIEWPOINT] 核心觀點
> 開了 VPN 與 DoH／DoT，內網主機名為什麼依然會洩漏？因為傳輸加密只擋住路徑上的旁觀者，擋不住你主動把查詢送過去的解析器；而你在網卡上「以防萬一」多填的每一個備用 DNS，只要內網名稱回傳 `NXDOMAIN`，就可能把整個內部服務拓撲送出信任邊界。避免 DNS 洩漏的本質不是多加一層加密，而是先管住「誰有資格看到內網名稱」。

在 Windows 和 macOS 上，更穩妥的做法是讓本機 AdGuard Home 接收系統查詢。普通網域走指定 DNS。內網網域與全域後備都只走受信任的公司 DNS。同時關閉會繞過這條路徑的旁路。

> **適用對象與邊界**：面向需要在辦公室、住家與公司 VPN 之間切換的 Windows、macOS 筆記型電腦。方案是在本機安裝 AdGuard Home，讓系統 DNS 指向 `127.0.0.1`。本文依據 Microsoft、AdGuard、IETF 與 Apple 官方文件整理。範圍包括 Windows 用戶端對 NXDOMAIN 的行為、名稱解析旁路，以及 DNS 隱私風險。也包括 AdGuard Home 的上游語法、後備 DNS、監聽位址、管理驗證與查詢日誌。查核日期 2026-11-30（Asia/Singapore）。

文中的 `10.10.0.53`、`192.168.1.1`、`corp.example.com` 都是範例，部署時換成實際值。標為「建議」的內容是工程判斷，不是官方規定。本文沒有在真實內網或特定版本上做解析實測，落地前應先在可控環境驗證。

## 一、洩漏是什麼：名稱離開信任邊界，就已經出事

公司的 Git、內部看板和資料庫通常有自己的內網網域。筆記型電腦在辦公室、住家和 VPN 之間切換時，常見做法是在網卡上填兩個 DNS。一個負責普通網域，一個負責公司內網。

這並不是分流。對 Windows DNS 用戶端來說，兩個位址是容錯，不是依網域分流。更關鍵的是：所謂「洩漏」，不是只有「解出了不該公開的 IP」。只要內網名稱到達不受信任的解析器，這次查詢本身就已經離開信任邊界。對方即使回 `NXDOMAIN`（網域不存在），也已經看到你問了什麼。

IETF 的 DNS 隱私考量指出：DNS 資料公開，不等於單筆查詢可以公開。一筆查詢會同時暴露查詢者與查詢內容（QNAME）；把多筆查詢連起來，還能看出使用習慣。[1] 查 `git.corp.example.com`，洩漏的不只是一個字串，還包括「這裡有 Git」「內網後綴是 `corp.example.com`」「主機怎麼命名」。這些資訊足以描繪服務拓撲。

同一份文件還寫道：遞迴解析器幾乎能看到用戶的全部 DNS 流量，「your recursive resolver knows a lot about you」；伺服器上本來就有查詢日誌這類收集手段。資料可能被保存較長時間，或基於研究、安全分析、監控等用途提供給第三方。網路上也存在被動 DNS（passive DNS）觀測點，會收集 DNS 資料並提供給第三方。[1] 本文不主張某一家公共 DNS 或某一份威脅情報庫「一定會」記下你的內網名稱；這裡能確定的是：名稱一旦送出，就不再只由你控制它會被誰記錄、保存多久、是否再分發。

因此，把兩套 DNS 直接填進網卡，會同時踩到解析失敗與洩漏。

第一種填法：首選填公共或指定 DNS，備用填公司 DNS。內網名稱 `git.corp.example.com` 會先送到首選伺服器。那臺伺服器不認識這個名字時，會回 `NXDOMAIN`。Microsoft 說明，任何一個 DNS 伺服器回了 Name Error，這次查詢就結束。用戶端不會再用下一臺伺服器重試。

只有在前一個伺服器無法連線、沒有回應時，才會改問後面的伺服器。[2]

結果有兩層。一層是解析失敗：明明備用的公司 DNS 解得出這個名字，系統也不會再問它。另一層才是洩漏：這個內網名稱已經送到不受信任的解析器。

第二種填法：首選填公司 DNS，備用填公共 DNS。公司 DNS 正常時，內網名稱通常不會外送。可是一旦公司 DNS 無回應——例如離開辦公室、VPN 還沒連上、或暫時逾時——Windows 就會把同一條查詢送給備用伺服器。[2] 這正是「容錯」生效的時候，也是內網名稱最容易洩漏的時候。

Microsoft 也提醒：`nslookup` 這類工具的解析行為和系統 DNS 用戶端不同。[2] 驗證時不要只看 `nslookup` 的結果。

## 二、威脅模型：傳輸加密，不等於解析器受信任

要管住查詢去向，先分清兩件事。一件是路徑上有沒有人能讀到明文查詢；另一件是接收查詢的解析器是否在信任邊界內。DoH、DoT 可以處理前一件，處理不了後一件。

| 威脅 | 能看到什麼 | 只加密傳輸夠不夠 |
|---|---|---|
| 不受信任的解析器，例如公共 DNS，或電信業者、咖啡館經 DHCP 下發的 DNS | 完整的查詢名稱 | 不夠。加密只保護到達該解析器之前的路徑，解析器本身仍看得到名稱 |
| 主 DNS 無回應時的容錯路徑 | 同一條查詢被送到備用或後備伺服器 | 不夠。這是協定與用戶端的回退行為，不是加密能關閉的 |
| 路徑上的旁觀者（明文 DNS） | 線路中的查詢內容 | 加密 AdGuard Home 到上游這一截，可以降低這類風險 |
| 旁路：IPv6 DNS、瀏覽器自帶安全 DNS、VPN 下發的 DNS、DHCP 改寫、本機 LLMNR / NetBIOS、macOS 的 iCloud Private Relay | 查詢根本不經過本機分流 | 不夠。要先讓查詢回到受信任的路徑 |

RFC 9076 把「stub 解析器到遞迴解析器」之間，視為竊聽者最值得監聽的位置，因為這裡幾乎還沒有快取可減少流量。它也明確區分：遞迴解析器可以就在這臺電腦上，此時這一段攻擊面被限制在本機；若改用公共 DNS，攻擊面就變成到那臺公共解析器之間的整段網際網路。裝置經 DHCP 自動設定時，常見情況正是指向業者或公眾網路的遞迴解析器。[1]

這也說明本機 AdGuard Home 的安全意義。它不是「再裝一個廣告過濾器」。它把第一個遞迴點放回本機，讓內網名稱有機會在離開電腦前就被分流。

加密只能補上路徑這一環。RFC 寫得清楚：加密傳輸能減輕對 DNS 內容的被動監視，但仍有殘餘風險；更重要的是，上游解析器作為「促成通訊的一方」，本來就能觀察、收集和轉移這些資料。[1] 所以，普通網域的上游若支援 DoH，可以用 `https://` 語法加密 **AdGuard Home 到上游** 這一截。[3] 路徑上的觀察者不容易讀到查詢內容，但上游仍然看得到它收到的名稱。內網網域的分流規則，並不因為啟用 DoH 就變得可有可無。

旁路同樣屬於威脅模型，而不是安裝後再順便檢查的細節：

- **DHCP 下發的 DNS。** 若網卡仍設成自動取得 DNS，連上新網路並完成 DHCP 租約後，用戶端可能改用該網路提供的 DNS 伺服器。RFC 9076 把經 DHCP 自動指向業者遞迴解析器，寫成常見情況；Windows 也可以把介面重設回「使用 DHCP 指定的 DNS」。[1][4] 這正是確認分流可用後，要把系統 DNS 手動設成 `127.0.0.1` 的原因之一。新出現的介面，例如 VPN 虛擬網卡，若仍是自動取得，同樣可能被下發不受信任的解析器。
- **IPv6 DNS。** Windows 的 IPv4 與 IPv6 DNS 是分開設定的。若 IPv6 仍指向不受信任的解析器，查詢可能根本不經過 `127.0.0.1`。
- **瀏覽器自帶的安全 DNS / DoH。** Firefox 的 Trusted Recursive Resolver 可以把查詢直接送到瀏覽器選定的解析器。Chrome 裡手動指定的 DoH 提供者也一樣。這些查詢不走作業系統的 DNS 用戶端。[5][6] Chrome 的自動升級預設是改走現有提供者的 DoH，不更換提供者；使用者仍可手動指定其他提供者。[6]
- **VPN 下發的 DNS。** 連上公司或第三方 VPN 後，系統或 VPN 用戶端可能另行指定 DNS。
- **Windows 的 LLMNR 與 NetBIOS。** 名稱解析不只走 DNS。Microsoft 說明，LLMNR 是次要的名稱解析協定。它會在同一子網路上以多播查詢。它不需要 DNS 伺服器，也不需要額外的 DNS 用戶端設定。[7] 在不可信的區域網路裡，單標籤名稱可能因此不過本機 AdGuard Home，而且回應來自同一鏈路上的其他裝置。`Resolve-DnsName` 加上 `-DnsOnly` 時，才不會發出 LLMNR 與 NetBIOS 查詢。[8] 若工作環境不依賴這兩種協定，建議用「Turn Off Multicast」等 DNS 用戶端原則關閉 LLMNR。Microsoft 也寫道，出於安全原因，DNS 用戶端預設會在公用網路上停用 NetBIOS 名稱解析。[7] 是否關閉，要看實際依賴，本文沒有實測關閉後的相容性。
- **macOS 的 iCloud Private Relay。** Apple 說明，Private Relay 主要保護 Safari 瀏覽，但也包含所有 DNS 名稱解析請求。[9] 若在工作用的 Mac 上開啟它，查詢可能不再經過本機 AdGuard Home。需要讓內網名稱留在公司網路時，應確認 Private Relay 已關閉，或該網路會依政策封鎖它。[9][10]

## 三、先決定哪些伺服器可以收到內網網域

本機 AdGuard Home 改變一件事。它把「要不要把這條名稱送出去」，從網卡上的兩個位址，改成一組明確的上游規則。

下面用三個範例值。指定 DNS 為 `10.10.0.53`，公司內網 DNS 為 `192.168.1.1`，公司網域後綴為 `corp.example.com`。這些都是範例，部署時換成實際值。

| 查詢場景 | 送到哪裡 | 目的 |
|---|---|---|
| 普通網域，例如 `example.com` | 優先查詢 `10.10.0.53` | 日常解析走指定上游 |
| 主 DNS 無回應 | 使用 `192.168.1.1` 回退 | 後備本身仍在信任邊界內 |
| 內網網域，例如 `git.corp.example.com` | 直接查詢 `192.168.1.1` | 內網名稱不進指定上游 |

分流規則決定優先使用哪個上游。這還不夠。AdGuard Home 的後備 DNS 定義是：當上游 DNS 伺服器沒有回應時使用。[3] 官方文件沒有逐條寫「網域專用上游失敗時，這條查詢一定會、或一定不會進入全域後備」。出於保守，應假設：指定的內網上游若無回應，全域後備仍可能接到這條查詢。

因此，如果公司要求內網網域留在公司網路，就不要把公共 DNS 填進全域後備。本文的建議是：內網網域的指定上游和全域後備，都設成公司 DNS。

這是取捨，不是沒有代價。公司 DNS 不可達時，內網查詢會失敗。若它同時承擔全域後備，指定上游也不可達時，普通網域同樣可能失敗。

對經常換網路的筆電，較實用的做法如下。把公司 DNS 配在辦公室和公司 VPN 都能連到的位址。這樣，內網名稱有固定的查詢路徑；指定上游故障時，普通網域也還能走同一個受信任的後備。

## 四、本機解析器自己的安全邊界

從 [AdGuard Home 官方發布頁](https://github.com/AdguardTeam/AdGuardHome/releases/latest) 下載與作業系統和 CPU 架構相符的版本。解壓後進入目錄。Windows 範例路徑是 `C:\AdGuardHome`。macOS 10.15 Catalina 及更新版本，官方要求把工作目錄放在 `/Applications` 裡，範例路徑是 `/Applications/AdGuardHome`。[11][12]

官方建議的順序是：先以前臺方式啟動並完成初始化精靈，再註冊成系統服務。[11]

首次啟動時，AdGuard Home 會在 `0.0.0.0:3000` 監聽管理介面，也就是所有網卡都能連到這個埠。[11] 這不是小細節。管理頁能看到查詢日誌，也能改上游規則。若只給本機用，建議一開始就指定回環位址，避免同一 Wi-Fi 或區域網路裡的其他裝置在初始化期間打開管理頁。

**Windows**，以系統管理員身分打開 PowerShell：

```powershell
cd C:\AdGuardHome
.\AdGuardHome.exe --web-addr 127.0.0.1:3000
```

**macOS**，在終端機執行：

```bash
cd /Applications/AdGuardHome
sudo ./AdGuardHome --web-addr 127.0.0.1:3000
```

`--web-addr` 的格式是 `host:port`，用來指定管理介面的監聽位址，命令列參數會覆寫設定檔。[3]

然後打開 `http://127.0.0.1:3000`。精靈會詢問要用哪個介面提供一般 DNS。若只在這臺電腦上使用，選擇回環裝置（`localhost` / `lo`，位址通常是 `127.0.0.1`）。[12] 管理埠可以用 `3000` 或其他空閒埠，DNS 埠保留 `53`。

初始化完成後，確認三件事：

- 管理介面監聽 `127.0.0.1` 與你選定的埠。若精靈結束後位址不是回環，先停止行程，把 `AdGuardHome.yaml` 裡的 `http.address` 改成例如 `127.0.0.1:3000`，再啟動。[13]
- DNS 服務監聽 `127.0.0.1:53`。官方設定項是 `dns.bind_hosts` 與 `dns.port`。[3][12]
- 管理驗證已開啟。官方說明：`users` 設成空清單（`[]`）時，驗證會被關閉。[3] 即使只聽回環，同一臺電腦上的其他行程也能連到管理頁與查詢日誌。初始化時應設定管理帳號，不要留下未驗證的管理介面。

只監聽回環位址時，同一 Wi-Fi 或區域網路裡的其他裝置，不能直接連到這兩個服務。這是本機解析器該有的預設邊界。

查詢日誌本身也是敏感資料。它正是用來確認分流有沒有把內網名稱送錯地方；因此它也會留下你查過的名稱。官方提供 `querylog.enabled`、`querylog.file_enabled`、輪替週期 `interval`，以及可把指定主機排除在日誌外的 `ignored`；`dns.anonymize_client_ip` 則可在日誌與統計裡匿名化用戶端 IP。[3] 

驗證分流時需要看日誌。但不要把能讀日誌的管理介面敞在區域網路上。也不要把工作目錄開放給不相關的帳號寫入或讀取。

官方「安全運行」文件要求：安裝目錄與二進位的擁有權和權限應限制，避免普通使用者改寫程式。[12]

然後再註冊服務，讓開機後仍由本機提供 DNS：

**Windows**：

```powershell
.\AdGuardHome.exe -s install
.\AdGuardHome.exe -s start
```

**macOS**：

```bash
sudo ./AdGuardHome -s install
sudo ./AdGuardHome -s start
```

傳給 `-s install` 的命令列參數會一併套用到服務。[3] 若初始化時用了 `--web-addr`，安裝服務時請帶上同一個參數。常用的服務控制還有 `stop`、`restart`、`status` 和 `uninstall`。[11]

## 五、設定內網分流，並檢查旁路

進入 **設定 → DNS 設定**，在「上游 DNS 伺服器」中每行填一條：[3]

```text
10.10.0.53
[/corp.example.com/]192.168.1.1
```

`[/corp.example.com/]192.168.1.1` 表示 `corp.example.com` 及其子網域都送到公司 DNS，其他查詢走預設上游 `10.10.0.53`。這種寫法來自 dnsmasq 風格的網域專用上游，官方說明它本來就是為內網名稱伺服器準備的。[3]

在「後備 DNS 伺服器」中填：

```text
192.168.1.1
```

先用 AdGuard Home 的查詢日誌確認分流無誤，再把 Windows 目前網卡、或 macOS 目前網路服務的 DNS 設成 `127.0.0.1`。先記下原來的設定，便於本機解析器停止時恢復。[11] 不要把 DNS 留在「自動取得」，否則換網路後可能再次接受 DHCP 下發的解析器。[1][4]

設定完成後，按第二章的威脅模型逐項檢查旁路。旁路包括 IPv6 DNS、瀏覽器自帶安全 DNS、VPN 或新介面的 DNS。也包括 Windows 的 LLMNR / NetBIOS，以及 macOS 的 Private Relay。若系統會走 IPv6 DNS，建議把 IPv6 DNS 也設成 `::1`，並讓 AdGuard Home 的 `dns.bind_hosts` 同時包含 `127.0.0.1` 與 `::1`。[3] 這是建議，本文沒有實測。

### 5.1 2025–2026 標準與威脅更新：NIST SP 800-81、CISA Protective DNS 與 DoH 旁路（2027-01 核實）

2025 至 2026 年間，DNS 安全治理從「單純防明文竊聽」進一步轉向「把解析器本身當成安全控制點」，有三個與本文直接相關的更新：

- **NIST 發布最終版《Secure DNS Deployment Guide》（文件依據）**：NIST 於 **2026 年 3 月 19 日**正式發布安全 DNS 部署指南最終版，系統化規範了 DNSSEC、加密傳輸（DoT/DoH）與企業內部解析器的信任邊界[18][19]。它與本文第二節的結論一致：**加密傳輸只保護鏈路，不取代解析器授權邊界**。
- **CISA Protective DNS（文件依據）**：美國 CISA 於 **2026 年 12 月**更新《Protective DNS Fact Sheet》，強調企業與政府機構應將所有端點 DNS 查詢收斂至受控的防護型解析器，在解析層就阻斷惡意網域與資料外滲通道[20]。
- **DoH（443 埠）讓純網路層攔截失效（文件依據／媒體報導）**：歐盟 CRA 配套的 VPN 標準草案 **ETSI EN 304 620** 在修訂中明確指出，VPN 客戶端只能可靠識別傳統 53 埠與 DoT 853 埠，**走 443 埠的 DoH 無法單靠傳輸層埠號識別**[21]。同時，DomainTools 在 2026 年的調查亦記錄了攻擊者與封鎖環境下透過 DNS 通道繞過監控的實例[22]。因此，企業端點除了本機分流，還必須透過作業系統策略（如企業瀏覽器政策停用未受控的第三方 DoH）封堵應用層旁路。

## 六、工程問題：Windows 上的埠被佔用

### 6.1 管理埠 `3000` 被佔用

**現象**：首次啟動時管理頁打不開，或程式提示位址已被佔用。

**原因**：本機已有其他服務在聽 `3000`。官方首次啟動預設是 `0.0.0.0:3000`；若你改成只聽 `127.0.0.1:3000`，衝突範圍會縮小到回環位址，但仍可能碰上本機上的其他程式。[11]

**做法**：首次初始化可以改用空閒埠，以前臺方式啟動，再打開對應位址。例如改用 `3001`：

```powershell
.\AdGuardHome.exe --web-addr 127.0.0.1:3001
```

然後打開 `http://127.0.0.1:3001`，並在精靈裡把管理埠設成 `3001`。

若已經完成初始化並安裝了服務，先執行 `.\AdGuardHome.exe -s stop`，把 `AdGuardHome.yaml` 中的 `http.address` 改成 `127.0.0.1:3001`，儲存後再執行 `.\AdGuardHome.exe -s start`。[13] 官方提醒：修改這個 YAML 時，服務必須先停；否則執行中的行程會覆寫你剛改的檔案。[3]

### 6.2 DNS 埠 `53` 被佔用

**現象**：AdGuard Home 無法監聽 `53`，或系統 DNS 已指向 `127.0.0.1`，但查詢沒有進入 AdGuard Home。

**原因**：一般 DNS 查詢使用埠 `53`。網卡上填 `127.0.0.1` 時，必須讓本機回環位址騰出這個埠。[11]

**做法**：先查 UDP 和 TCP 是誰在聽：

```powershell
Get-NetUDPEndpoint -LocalPort 53 -ErrorAction SilentlyContinue |
    Select-Object LocalAddress, OwningProcess

Get-NetTCPConnection -LocalPort 53 -State Listen -ErrorAction SilentlyContinue |
    Select-Object LocalAddress, OwningProcess
```

再用 `Get-Process -Id <PID>` 確認是哪個程式。如果已有服務只監聽另一個網卡位址，可以讓 AdGuard Home 只綁定 `127.0.0.1:53`（設定 `dns.bind_hosts`）。如果已有服務綁定回環位址或所有 IPv4 位址，就先調整那個服務的監聽設定，再啟動 AdGuard Home。

## 七、驗證：解析是否正確，查詢有沒有跑出去

驗證要同時看兩件事：名稱有沒有解對，以及查詢實際送到了哪裡。後者以 AdGuard Home 的查詢日誌為準。記住日誌本身也是敏感資料，驗證結束後不必無限期保留檔案日誌。

1. **查普通網域。** Windows 執行 `Resolve-DnsName example.com -Server 127.0.0.1 -DnsOnly`。[8] macOS 執行 `dig @127.0.0.1 example.com`。這兩個命令都是直接問 `127.0.0.1`。它們確認 AdGuard Home 本身能解析。再在查詢日誌裡核對走的是指定上游。它們還不能證明系統 DNS 已經改成 `127.0.0.1`。
2. **查一個真實的內網網域。** 確認回傳預期的內網 IP。查詢日誌應顯示使用公司 DNS，而不是指定上游或任何公共解析器。

再用瀏覽器或實際業務用戶端連一次。確認應用程式也走這套設定。它不應改走瀏覽器自帶的安全 DNS，或 macOS 的 Private Relay。
3. **模擬主 DNS 無回應。** 暫時把普通網域的主上游改成一個已知不可達的位址。查一個未快取的普通網域。確認後備 DNS 接管，然後恢復主上游。官方把後備定義為上游無回應時使用；這一步用來確認你的版本在這種情況下確實會切換。[3]
4. **驗證離開公司網路時的行為。** 斷開公司 VPN 後，再查一個未快取的內網網域，檢查請求是否仍只送到受信任的上游。公司 DNS 不可達時，內網查詢可能失敗；這比把名稱送給公共 DNS 更可接受。若公司 DNS 同時是全域後備，指定上游也不可達時，普通網域同樣可能失敗。同時再看一次網卡 DNS 是否仍是 `127.0.0.1`，以及有沒有新的介面被 DHCP 寫入其他 DNS。

前兩步只證明「規則寫對了」。後兩步才比較接近真實切換網路時會遇到的洩漏與可用性邊界。

## 八、邊界與未驗證項

- 本文依據官方文件整理，沒有在真實公司網路、特定 Windows / macOS / AdGuard Home 版本上做解析實測。
- Windows 對 `NXDOMAIN` 不再詢問備用 DNS 的說明，來自 Microsoft 的 DNS 用戶端逾時文件。適用範圍寫的是受支援的 Windows 用戶端。[2] 本文沒有引用 Apple 對 macOS 解析器的同等說明，因此不把同一句話直接套到 macOS。macOS 採用同一套本機分流，是為了讓查詢路徑一致，不是因為本文驗證了 macOS 的備用 DNS 行為。
- 「網域專用上游無回應時，全域後備可能接到這條查詢」是對官方後備定義的保守解讀，不是文件裡的逐字保證。把後備設成公司 DNS，是洩漏防護上的建議。
- RFC 9076 說明遞迴解析器與被動 DNS 觀測點可以收集、保存或再分發查詢資料。[1] 本文沒有核對任何一家公共 DNS、被動 DNS 服務或威脅情報庫的實際留存政策。也不聲稱某次內網查詢「一定會」出現在這些資料集裡。
- IPv6 DNS 設成 `::1`、瀏覽器關閉或避開自帶安全 DNS、檢查 VPN 與 DHCP 下發的 DNS、關閉 LLMNR / NetBIOS、關閉 Private Relay，依系統與用戶端而不同。本文只引用官方已寫明的機制與原則名稱，不給未核對過的逐步點擊路徑；關閉本機多播名稱解析的相容性未經實測。
- 啟用 DoH 只加密 AdGuard Home 到上游這一截；上游仍看得到查詢名稱。這是協定本身的邊界，不是某一家上游的特例。
- 把公司 DNS 同時用作全域後備，會在公司 DNS 不可達時影響普通網域的解析。這是有意的取捨。

## 九、攻擊者能力分級

第二章按威脅種類列表。這裡按攻擊者能做什麼分級，避免把「加密了」和「解析器可信」混成一件事。分級依據是 RFC 9076 已寫明的觀察位置，不是對某一家服務的實測。

| 級別 | 攻擊者能做什麼 | 能看到或改變什麼 | 本文對策的邊界 |
|---|---|---|---|
| 1. 路徑上的被動旁觀者 | 讀取明文 DNS | 查詢名稱與回應 | 加密 AdGuard Home 到上游這一截，可以降低這一級的可見性。解析器本身仍看得到名稱 |
| 2. 接收查詢的解析器 | 回答查詢，並可能記錄查詢 | 完整查詢名稱，以及查詢者與查詢內容的對應 | 傳輸加密擋不住這一級。內網名稱只能送到受信任的解析器 |
| 3. 能改寫路徑或注入回應的一方 | 不只旁觀，還能改變查詢結果 | 查詢內容，以及用戶端最終採用的答案 | 本文的分流只決定名稱去向，不代替對回應真偽的驗證 |
| 4. 能改變本機解析路徑的設定 | 透過 DHCP、VPN、IPv6 DNS、瀏覽器 DoH 或 Private Relay 改走別的解析器 | 查詢可能根本不經過本機分流 | 要檢查旁路。只改上游加密不夠 |

RFC 9076 把 stub 解析器到遞迴解析器之間，視為竊聽者最值得監聽的位置。它也區分本機遞迴解析器與公共 DNS：前者把這一段限制在本機，後者把攻擊面擴到整段路徑。加密能減輕對 DNS 內容的被動監視，但上游作為促成通訊的一方，仍能觀察這些資料。[1]

因此，分級之後的判斷不變：先決定誰可以收到內網名稱，再決定路徑要不要加密，最後檢查有沒有旁路。第 3 級不是本文方案的防護目標。本文沒有討論 DNSSEC 或其他回應驗證機制。

## 十、驗證命令的預期輸出

第七節列了驗證步驟，但沒有寫預期看到什麼。下面給出判斷標準。輸出是示意，不是某次實測擷取。位址使用文件保留示例：普通上游用 `192.0.2.53`，公司 DNS 用 `198.51.100.53`。

### 10.1 直接詢問本機解析器

Windows：

```powershell
Resolve-DnsName example.com -Server 127.0.0.1 -DnsOnly
```

預期：

- 命令成功返回 `example.com` 的記錄，而不是連線失敗。
- AdGuard Home 查詢日誌出現這筆 `example.com`，上游是普通網域的指定上游，例如 `192.0.2.53`。
- 這一步不能證明系統 DNS 已經設成 `127.0.0.1`。它只證明本機解析器能回答，而且這筆查詢進了 AdGuard Home。

macOS 用 `dig @127.0.0.1 example.com`，判斷標準相同：有回答，且查詢日誌裡的上游符合分流規則。

### 10.2 內網名稱只走公司 DNS

查一個內網名稱，例如 `git.corp.example.com`。

預期：

- 返回的是預期的內網位址，或者在公司 DNS 不可達時明確失敗。
- 查詢日誌顯示這筆查詢送到公司 DNS，例如 `198.51.100.53`。
- 失敗也可以接受。把內網名稱送到公共解析器並得到 `NXDOMAIN`，不算通過。

### 10.3 主上游無回應時看後備

暫時把普通網域的主上游改成不可達位址，再查一個未快取的普通網域。

預期：

- 查詢最終有結果，或明確失敗。
- 查詢日誌能看出後備是否接管。若後備是公司 DNS，普通網域的後備查詢會出現在公司 DNS 這一側。
- 測完後恢復主上游。

### 10.4 離開公司網路

斷開公司 VPN 後，再查一個未快取的內網網域。

預期：

- 內網名稱仍然只送到受信任的上游，或因公司 DNS 不可達而失敗。
- 網卡 DNS 仍是 `127.0.0.1`。若系統使用 IPv6 DNS，也要確認它仍指向本機。
- 沒有新介面被寫入其他 DNS。

若內網名稱出現在不受信任的上游日誌或公共解析路徑上，即使應用最後報錯，也應判定為未通過。

## 十一、強反方辯護：為什麼多數企業寧可容忍部分 DNS 洩漏，也不強制本機分流？

如果站在企業 IT 維運與資安主管的務實立場，反對在員工筆電全面推行本機 AdGuard Home 分流的理由其實很硬：

1. **支援成本與斷網事故遠高於內網命名暴露的實際風險**：員工在飯店、機場、咖啡廳連上強制認證入口（Captive Portal）時，本機 `127.0.0.1` 分流極易導致認證頁打不開。只要一個主管在出差時連不上網，IT 支援工單就會立刻要求撤銷規則。
2. **終端機組態漂移（Snowflake Drift）**：一旦允許每台筆電自行維護本機解析規則與上游清單，這套設定很快會脫離 MDM 統一控管，變成出了問題沒人敢動的黑盒。
3. **威脅優先級不對等**：在許多公司裡，內網主機名就算偶爾洩漏給公共解析器，攻擊者沒有內網可達性依然打不進來；與其花力氣堵這條邊界，不如把預算投在零信任存取（ZTNA）與多因素認證。

**這個反方立場的邊界在哪裡？** 如果你的組織本來就有 MDM 與企業級 ZTNA 用戶端（例如內建受控 Split-DNS 的工具），確實不該讓個人手工維護本機解析器。本機分流真正值得做的場景，是**尚未部署統一 ZTNA、但內網網域命名本身就包含敏感資訊（客戶代號、併購專案、未公開環境拓撲）**，或是工程師自己需要一條可驗證、不依賴作業系統預設盲猜的確定性解析路徑。

## 十二、留給讀者的幾個問題

1. 你現在用的電腦上，如果立刻在終端機查詢一個不存在的內部主機名，這個字串最後會落在哪幾台你**並不信任**的伺服器日誌裡？
2. 你的團隊把多少安全邊界建立在「內網網域外面看不到」這個假設上，卻從來沒有抓包驗證過它是否真的沒流出去？
3. 在「連線永遠不出錯的便利性」與「查詢絕不越界的確定性」之間，你的容忍線究竟畫在哪裡——是一次機場斷網就放棄，還是願意準備一套可一鍵切換的驗證腳本？

**延伸思考**：關於安全機制一旦摩擦過高、反而逼出繞過行為的結構性難題，見[安全存取資料庫](https://d94807974-commits.github.io/posts/secure-database-access/)；關於金融系統如何在邊界失守後仍靠不變數守住底線，見[金融交易系統的安全設計模式](https://d94807974-commits.github.io/posts/financial-trading-security-design-patterns/)。

## 參考資料

1. IETF，[RFC 9076：DNS Privacy Considerations](https://www.rfc-editor.org/rfc/rfc9076.html)。說明單筆 DNS 查詢會暴露 QNAME；明文路徑可被竊聽；加密傳輸只能減輕路徑上的被動監視；遞迴解析器能看到幾乎全部查詢，並可能以查詢日誌等方式收集、保存或再分發資料；亦提到被動 DNS 觀測點，以及經 DHCP 自動指向業者解析器的常見情況。查核日期：2026-11-30。
2. Microsoft Learn，[DNS client resolution timeouts](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/dns-client-resolution-timeouts)。說明 Windows DNS 用戶端在設定多臺 DNS 時的逾時與回退；Name Error 會結束本次查詢，只有前一個伺服器無法連線時才改問下一臺。亦提醒 `nslookup` 的行為與系統用戶端不同。查核日期：2026-11-30。
3. AdGuard DNS Knowledge Base，[Configuration](https://adguard-dns.io/kb/adguard-home/configuration/)。內容包括上游語法、網域專用上游、後備 DNS、監聽位址與查詢日誌。也包括修改 YAML 前須先停止服務。查核日期：2026-11-30。
4. Microsoft Learn，[Set-DnsClientServerAddress](https://learn.microsoft.com/en-us/powershell/module/dnsclient/set-dnsclientserveraddress)。`-ResetServerAddresses` 可將介面重設為使用 DHCP 指定的 DNS 伺服器位址。查核日期：2026-11-30。
5. Firefox Source Docs，[DNS over HTTPS (Trusted Recursive Resolver)](https://firefox-source-docs.mozilla.org/networking/dns/dns-over-https-trr.html)。Firefox 可用 DoH 向指定解析器查詢，而不完全依賴作業系統的 DNS 用戶端。查核日期：2026-11-30。
6. Chromium，[DNS over HTTPS](https://www.chromium.org/developers/dns-over-https/)。Chrome 的自動升級預設是改走現有提供者的 DoH，不更換提供者；使用者仍可手動指定其他 DoH 提供者。查核日期：2026-11-30。
7. Microsoft Learn，[ADMX_DnsClient Policy CSP](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-dnsclient)。說明 LLMNR 會在同一子網路上以多播查詢、不需要 DNS 伺服器；可用「Turn Off Multicast」關閉 LLMNR。並說明 DNS 用戶端預設會在公用網路上停用 NetBIOS 名稱解析，理由是安全。查核日期：2026-11-30。
8. Microsoft Learn，[Resolve-DnsName](https://learn.microsoft.com/en-us/powershell/module/dnsclient/resolve-dnsname)。`-Server` 指定要查詢的 DNS；`-DnsOnly` 只走 DNS 協定，不發 LLMNR 與 NetBIOS 查詢。查核日期：2026-11-30。
9. Apple Support，[iCloud Private Relay security](https://support.apple.com/guide/security/icloud-private-relay-secad8ce3233/web)。說明 Private Relay 主要保護 Safari 瀏覽，但也包含所有 DNS 名稱解析請求。查核日期：2026-11-30。
10. Apple Developer，[Prepare your network or web server for iCloud Private Relay](https://developer.apple.com/icloud/prepare-your-network-for-icloud-private-relay/)。說明 Private Relay 會保護 DNS 解析查詢；企業或學校網路若需審核流量，可以依文件所述方式讓用戶端提示關閉 Private Relay。查核日期：2026-11-30。
11. AdGuard DNS Knowledge Base，[Getting started](https://adguard-dns.io/kb/adguard-home/getting-started/)。官方發布與安裝、首次啟動監聽 `0.0.0.0:3000`、服務控制，以及 macOS 工作目錄應放在 `/Applications`。查核日期：2026-11-30。
12. AdGuard DNS Knowledge Base，[Setting up AdGuard Home securely](https://adguard-dns.io/kb/adguard-home/running-securely/)。本機使用時應選擇回環裝置；可用 `dns.bind_hosts` 限制監聽位址；安裝目錄與二進位應限制擁有權和權限。查核日期：2026-11-30。
13. AdGuard DNS Knowledge Base，[FAQ：How do I change dashboard interface’s address?](https://adguard-dns.io/kb/adguard-home/faq/)。停止服務後修改 `http.address`，例如改為只在回環位址監聽，再啟動服務。查核日期：2026-11-30。
- [18] NIST 新聞稿，Secure Domain Name System (DNS) Deployment Guide | Final publication（2026-03-19）：<https://www.nist.gov/news-events/news/2026/03/secure-domain-name-system-dns-deployment-guide-final-publication>
- [19] NIST 出版物，Secure Domain Name System (DNS) Deployment Guide：<https://www.nist.gov/publications/secure-domain-name-system-dns-deployment-guide-5>
- [20] CISA，Protective DNS Fact Sheet（2026-12）：<https://www.cisa.gov/sites/default/files/2026-12/protective-dns-fact-sheet.pdf>
- [21] ETSI STAN4CRA / EN 304 620-1 修訂紀錄（DoH 與 port 53/853 識別邊界）：<https://labs.etsi.org/rep/stan4cra/en-304-620-1/-/commit/750222f5a7d4c5f533af7d3fe6ff854f8f245b68>
- [22] DomainTools Investigations，It Always Comes Back to DNS（2026）：<https://dti.domaintools.com/securitysnacks/it-always-comes-back-to-dns-iranian-vpn-over-dns-activity-in-the-2026-conflict>

