# Donald's Blog

工程師視角的技術筆記與讀書筆記。

- 網站：<https://d94807974-commits.github.io/>
- 原始碼：<https://github.com/d94807974-commits/d94807974-commits.github.io>

## 結構

- `content/posts/`：文章
- `content/about.md`、`content/writing-standards.md`：關於與寫作規範
- `static/visual/`：圖解版單頁 HTML
- `static/images/`：文章配圖
- `layouts/`：Markdown、JSON Feed、llms.txt 與 robots.txt 等輸出模板
- `themes/PaperMod/`：主題（git submodule）
- `WRITING_GUIDE.md`：寫作規範，與網站上的「寫作規範」頁內容相同

## 本機建置

使用 Hugo extended 0.169.0，與 GitHub Actions 中的版本一致。

```bash
git submodule update --init --recursive
hugo --minify
```

產生的網站在 `public/`。

## 部署

推送到 `main` 後，`.github/workflows/hugo.yml` 會用 Hugo 建置，並透過 GitHub Pages 發布。同一次建置也會把產物鏡像到 `cloudzyro` 分支。
