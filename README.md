# AI 落地案件媒合平台（公開示範）

程式設計概論期末專題的公開示範網站：<https://90136lin-cloud.github.io/ai-matching-platform/>

這個倉庫只放建置好的網站檔案。網站在瀏覽器裡用 Pyodide 執行專題的 Python 後端（FastAPI 的同一套程式、SQLite、pandas），不需要伺服器；資料庫存在瀏覽器裡，「設定」可以清除示範資料。

- 示範帳號：登入頁有一鍵登入，密碼都是 `demo1234`，人物、公司和案件全部是虛構的。
- 介面設計取自團隊專案「AI 落地案件媒合平台」，經同學同意使用；字型授權見 `fonts/zev-hei-tc/LICENSE.md`。
- Pyodide（MPL-2.0）放在 `pyodide/`。
