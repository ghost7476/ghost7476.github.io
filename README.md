# ghost7476.github.io — 心智圖學習基地總入口

> 🤖 **製作聲明**：本專案由 AI 協助製作。

這是 `https://ghost7476.github.io/` 的 GitHub Pages 個人主站入口頁，集中收錄所有心智圖學習專案。

## 上線步驟（只需做一次）

1. 到 GitHub 建立一個公開 Repository，名稱**必須完全相同**：`ghost7476.github.io`
2. 提醒：`pet-care-cards` 目前 About 區尚未顯示 Pages 網址，請順便到 `https://github.com/ghost7476/pet-care-cards/settings/pages` 確認已開啟 GitHub Pages，首頁的連結 `https://ghost7476.github.io/pet-care-cards/` 就能直接連進去！
3. 在本資料夾執行以下指令推送上去：

```powershell
Set-Location "D:\Side Project\心智圖專案\ghost7476.github.io"
git init
git branch -M main
git add .
git commit -m "feat: add personal Mindmap Learning Hub portal"
git remote add origin https://github.com/ghost7476/ghost7476.github.io.git
git push -u origin main
```

4. 到 GitHub 該 Repo 的 **Settings → Pages → Source** 確認為 `Deploy from a branch (main / root)`，約 1 分鐘後開啟 `https://ghost7476.github.io/` 即可看到總覽首頁！
