# 校園載具管理系統 - GitHub Pages 部署說明

這個資料夾可以直接上傳到 GitHub Pages，不需要伺服器，也不需要 XOOPS 上傳權限。

內容：

- `index.html`：網站主程式
- `載具清單.xlsx`：資料來源（要和 index.html 放在同一層）
- `.nojekyll`：告訴 GitHub Pages 不要用 Jekyll 處理

---

## 一、建立 GitHub Repository

1. 登入 GitHub：https://github.com
2. 右上角「+」→「New repository」
3. Repository name 例如：`tljh-info-equiment`
4. 選擇 **Public**
5. 按「Create repository」

## 二、上傳檔案

1. 進入剛建立的 repository
2. 按「Add file」→「Upload files」
3. 把這個資料夾裡的 `index.html`、`載具清單.xlsx`、`.nojekyll` 全部拖上去
4. 按「Commit changes」

> `.nojekyll` 是隱藏檔，Windows 檔案總管要開啟「檢視 → 顯示 → 隱藏項目」才看得到。
> 如果沒有上傳到也不會影響基本運作。

## 三、啟用 GitHub Pages

1. 進入 repository 的「Settings」
2. 左側選「Pages」
3. Build and deployment：
   - Source：**Deploy from a branch**
   - Branch：**main**，資料夾選 **/(root)**
4. 按「Save」
5. 等 1～2 分鐘，網址會顯示在 Pages 頁面上：

```
https://<你的GitHub帳號>.github.io/tljh-info-equiment/
```

## 四、更新資料

之後只要更新 `載具清單.xlsx`：

1. 進入 repository
2. 點 `載具清單.xlsx`
3. 右上角「...」→「Upload files」或「Edit」
4. 上傳新的 xlsx 覆蓋
5. Commit changes
6. 等約 1 分鐘，重新整理網頁即可

不需要再進入 XOOPS，也不需要上傳 html。

## 五、修改 XOOPS 選單連結

到 XOOPS 後台，把「校園載具管理系統」的連結改成新的 GitHub Pages 網址。

原本的舊網址可以保留，但資料不會再更新。

---

## 注意事項

- `index.html` 是用相對路徑讀取 `載具清單.xlsx`，所以兩個檔案一定要放在同一層。
- 網站是公開的，任何人都可以直接下載 `載具清單.xlsx`。
- 部署版的 `index.html` 已加入：

```html
<meta name="robots" content="noindex,nofollow">
```

避免 Google 搜尋引擎收錄。如果希望被搜尋到，可以把這行刪除。

- 原本頁面上的「選擇資料夾」按鈕沒有對應的 JavaScript 函式，點擊不會有作用。
  這不影響搜尋、排序、匯出 Excel，若需要我可以順便移除或修正。

---

## 更簡單的替代方案：Netlify Drop

如果不想用 GitHub：

1. 開啟 https://app.netlify.com/drop
2. 把整個資料夾拖進去
3. 立即得到一個網址
4. 更新資料時，重新拖曳資料夾即可

缺點是沒有 Git 的版本紀錄，且網站同樣是公開的。
