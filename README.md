# FANTASY KPOP GIRL GROUPS

這是修正版。原本連不上伺服器的原因不是 GitHub Pages，而是 Firebase 專案 `fgg1-b87d9` 尚未建立 Cloud Firestore 資料庫。

## Firebase 必須先完成的設定

1. 開啟 Firebase Console，進入專案 `fgg1-b87d9`。
2. 左側選單選擇 **Firestore Database**，按 **建立資料庫**。
   - 模式可先選正式版模式（Production mode）；稍後會套用本專案的 `firestore.rules`。
   - 地區選離玩家較近的位置，例如 `asia-east1`（台灣）或 `asia-northeast1`（東京）。建立後地區不能更改。
3. 左側選單選擇 **Authentication → Sign-in method**，啟用 **Anonymous（匿名）** 登入。
   - 修正版程式會自動匿名登入，Firestore Rules 會要求 `request.auth != null`，避免資料庫完全公開。
4. 回到 **Firestore Database → Rules**，把 `firestore.rules` 的內容貼上並發布。
5. 可選：若要自動清理過期房間，可使用 Firestore TTL 或排程後端。Firestore TTL 需要 Timestamp 型別欄位；目前程式的 `expiresAt` 是毫秒數字，適合後端排程判斷，不可直接當 TTL 欄位使用。未設定清理不影響遊戲。

## 部署

把修正版 `index.html` 覆蓋 GitHub repo 的 `index.html`，並把 `firestore.rules` 一起加入 repo 方便保存。GitHub Pages 更新後重新整理頁面即可。

## 這次修正內容

- 真正測試 Firestore 連線，不再只初始化 SDK 就顯示已連線。
- Firestore 尚未建立、規則拒絕、匿名登入未啟用、網路失敗時，顯示明確錯誤原因。
- 建立房間失敗時顯示錯誤，不再靜默無反應。
- 房號改用 Firestore `create()`，碰撞時自動換房號，不會覆蓋既有房間。
- 房間設定、玩家順序、偶像資料庫等更新改用 transaction，減少多人同時操作互相覆蓋。
- 加入 HTML 跳脫與圖片 URL 白名單，降低 XSS 風險。
- Firebase 設定貼上解析不再執行任意 JavaScript。
- 移除任何訪客都能掃描並刪除他人房間的自動清理邏輯。
- 加入匿名登入與 Firestore Rules，要求登入後才能存取房間資料。
