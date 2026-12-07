# HTML 編輯器

可同時編輯 HTML 原始碼與所見即所得畫面的編輯器。支援語法上色、整理排版和離線使用，也可以安裝成 App（PWA）。

## 檔案說明

| 檔案 | 用途 |
|---|---|
| `index.html` | 編輯器本體（單獨這一個檔案就能使用） |
| `manifest.webmanifest` | PWA 設定：名稱、圖示、可開啟 .html 檔 |
| `sw.js` | Service Worker：讓程式離線也能開啟 |
| `icons/` | App 圖示 |

## 使用方式一：單機直接使用（不需網路、不需安裝）

雙擊 `index.html`，用 Chrome 或 Edge 開啟就能使用。

- 這種方式所有編輯功能都能用，但沒有「安裝 App」和離線快取（瀏覽器規定 PWA 必須透過網站開啟）。
- 建議使用 Chrome 或 Edge：「儲存」可以直接寫回原檔案。Firefox 和 Safari 會改成下載檔案。

## 使用方式二：部署到 GitHub Pages（可安裝成 App、離線可用）

### A. 用網頁上傳（不需要會 git）

1. 登入 GitHub，按右上角 **+ → New repository**。
   - Repository name 例如 `html-editor`，選 **Public**，然後按 **Create repository**。
2. 在新的 repository 頁面按 **uploading an existing file**，把這個資料夾裡的**所有檔案和 icons 資料夾**拖進去，再按 **Commit changes**。
3. 到 **Settings → Pages**：
   - Source 選 **Deploy from a branch**
   - Branch 選 **main**，資料夾選 **/ (root)**
   - 按 **Save**
4. 等 1～2 分鐘，網址會是 `https://你的帳號.github.io/html-editor/`。
5. 用 Chrome 或 Edge 開啟這個網址，按網址列右邊的「安裝」圖示，或編輯器左上角的 **安裝 App**。

### B. 用 git 指令

```bash
git init
git add .
git commit -m "HTML 編輯器"
git branch -M main
git remote add origin https://github.com/你的帳號/html-editor.git
git push -u origin main
```

推送後一樣到 **Settings → Pages** 開啟，設定同上面的第 3 步。

### 更新版本

1. 修改檔案後重新上傳或 push。
2. **把 `sw.js` 裡的 `CACHE_VERSION` 數字加 1**，已安裝的使用者下次開啟時就會拿到新版。

## 你編輯的文件存在哪裡？

- **GitHub 只存放「編輯器程式」，不會存放你寫的文件。**
- 你「開啟」和「儲存」的 .html 檔都在**你自己的電腦**上（Chrome 和 Edge 會直接寫回原檔，其他瀏覽器則存到「下載」資料夾）。
- 未儲存的草稿暫存在**這台電腦的瀏覽器**裡（localStorage）。換電腦、換瀏覽器、清除瀏覽資料，或從單機版改用網站版時，都看不到之前的草稿。
- 免費帳號的 GitHub Pages 需要公開的 repository，所以別人看得到「編輯器的程式碼」，但看不到你的文件。

## 安裝成 App 之後

- 從桌面或開始選單開啟，會在獨立視窗執行，離線也能用。
- 在檔案總管對 .html 檔按右鍵 → **開啟檔案** → 選「HTML 編輯器」，就可以直接開啟編輯，「儲存」也會寫回原檔。這個功能只有 Chrome 和 Edge 桌面版支援。
- 移除 App：在 App 視窗右上角選單選「解除安裝」。
