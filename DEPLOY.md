# READY TO QUIT — 部署到 Vercel（給 fyusingai）

你的公開網址會是：**`https://ready-to-quit.vercel.app`**  
（Vercel 正式網域後綴是 **`.app`**，不是 `.all`。）

此資料夾與上層 `04-Lifecorp` 其他專案分開，只放本測驗要上線的檔案。

### 本機目前已設定（助理已代處理）

- 已在 `ready-to-quit` 目錄 **`git init`** 並完成初始 **commit**。
- 已設定 **`origin`**：`https://github.com/fyusingai/ready-to-quit.git`  
- **尚缺一步**：GitHub 上必須先存在 **`fyusingai/ready-to-quit`** 這個**空倉庫**，本機才能 `git push` 成功（否則會出現 `Repository not found`）。

---

## 資料夾裡有什麼

| 檔案 | 說明 |
|------|------|
| **`index.html`** | **Vercel 首頁**（請改這個檔做上線版本） |
| `ready-to-quit-flow.html` | 與目前流程相同的備份，可對照或手動同步 |
| `.gitignore` | 忽略系統雜檔 |
| `DEPLOY.md` | 本說明 |

若你習慣在上一層編輯 `../ready-to-quit-flow.html`，改完請再複製覆蓋本資料夾的 **`index.html`** 再 `git push`，朋友才會看到最新版。

```bash
cp ../ready-to-quit-flow.html ./index.html
```

---

## 一、註冊 Vercel 並連結 GitHub

1. 打開 **https://vercel.com/signup**
2. 選 **Continue with GitHub**，授權 Vercel 存取你的 GitHub（可依需求只開特定 repo）。
3. 完成後會進入 Vercel Dashboard。

---

## 二、在 GitHub 建立空倉庫

1. 用帳號 **[fyusingai](https://github.com/fyusingai)** 登入 GitHub。
2. 右上角 **+** → **New repository**。
3. **Repository name** 建議填：**`ready-to-quit`**（與網址一致，好記）。
4. 設 **Public**（或 Private 也可部署）。
5. **不要**加 README / .gitignore（本機已有檔案）。
6. 點 **Create repository**。

---

## 三、把本資料夾推上 GitHub（第一次）

**請先完成上一節「在 GitHub 建立空倉庫」**，再執行推送。

在終端機執行：

```bash
cd /Users/phoneyi/Documents/projects/04-Lifecorp/ready-to-quit
git push -u origin main
```

若你從未在本機加過 `origin`（或網址錯了），再補：

```bash
cd /Users/phoneyi/Documents/projects/04-Lifecorp/ready-to-quit
git remote remove origin 2>/dev/null
git remote add origin https://github.com/fyusingai/ready-to-quit.git
git branch -M main
git push -u origin main
```

若 `git push` 出現 **`Repository not found`**：代表 GitHub 上還沒有 `ready-to-quit` 這個 repo，或名稱／帳號打錯。請到 GitHub 建立**同名**空倉庫後再推一次。

推送時若要求登入，請用 **Personal Access Token**（HTTPS）或 **SSH**／**GitHub Desktop**。

推送時若要求登入，請用 **Personal Access Token** 或 **GitHub CLI**（`gh auth login`）。

---

## 四、Vercel 匯入專案並固定網址

（你已啟用 Vercel 並關聯 GitHub 時，從這裡接續即可。）

1. 打開 **https://vercel.com/dashboard** → **Add New…** → **Project**。
2. **Import Git Repository** 列表裡找到 **`fyusingai/ready-to-quit`**，點 **Import**。  
   - 若列表沒有：點 **Adjust GitHub App Permissions** 或 **Configure GitHub App**，勾選該倉庫（或 **All repositories**），儲存後重新整理頁面。
   - **前提**：上一節 `git push` 已成功，GitHub 上看得到程式碼。
3. 設定頁請確認：
   - **Framework Preset**：**Other**
   - **Root Directory**：`./`（不要指到子資料夾）
   - **Build Command**：留空
   - **Output Directory**：留空
4. **Project Name** 請填：**`ready-to-quit`**  
   → 這樣預設網域才是 **`https://ready-to-quit.vercel.app`**。  
   （若專案名被占用，Vercel 會改成 `ready-to-quit-xxx`；可在 **Settings → Domains** 查看或改回理想名稱。）
5. 點 **Deploy**。

部署完成後，把 **`https://ready-to-quit.vercel.app`** 傳給朋友即可。

---

## 五、之後你改設計時（讓朋友永遠看到最新）

1. 編輯本資料夾的 **`index.html`**（或從上層複製覆蓋後再提交）。
2. 在 `ready-to-quit` 目錄執行：

```bash
cd /Users/phoneyi/Documents/projects/04-Lifecorp/ready-to-quit
git add index.html
git commit -m "Update quiz"
git push
```

Vercel 會**自動**重新部署；同一個 **`ready-to-quit.vercel.app`** 網址不變，約數十秒內更新。

---

## 檢查清單

- [ ] GitHub 上已有 `fyusingai/ready-to-quit` 且內含根目錄 `index.html`
- [ ] Vercel 專案名為 `ready-to-quit`（或已確認 Domains 為 `ready-to-quit.vercel.app`）
- [ ] 用無痕視窗打開網址，確認不是舊快取（或硬重新整理）

有問題時可到 Vercel 該專案的 **Deployments** 查看建置日誌。
