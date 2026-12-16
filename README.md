# 營業稅速覽

「營業稅申報實務」重點速覽影片（1 分 54 秒）的播放網頁，由 Railway 從這個儲存庫部署。

- `public/index.html`：播放頁
- `public/vat-overview.mp4`：影片
- `Dockerfile`、`Caddyfile`：靜態檔案伺服器設定

要更換影片，覆蓋 `public/vat-overview.mp4` 後推送到 `main`，Railway 會自動重新部署。
