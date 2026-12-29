# Security Policy / 安全政策

## 回報漏洞
請透過 GitHub 的 private vulnerability reporting（若已啟用）或開 issue 描述影響範圍；**不要**在公開 issue 貼出任何密鑰、token 或真實主機資訊。

## 使用注意
- 本專案預設只在本機執行；不要把未加認證的介面公開到網際網路。
- 密鑰一律用環境變數注入，不要寫進程式碼或 commit。
- 發現歷史紀錄中曾出現的憑證，應立即在原服務重置/撤銷，改 repo 不能止血。

## 本 repo 特別事項
README 只放 `<...>` 佔位符，真正的邀請連結由維護者私下傳給受邀的人，不要 commit 進公開 repo；加入後裝置受 tailnet ACL 限制，僅能存取維護者開放的範圍。維護者已啟用 device approval 並定期檢查裝置清單。
