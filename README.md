# tailscale-onboarding-guide

把新裝置加入自己 Tailscale tailnet 的通用入門指南（範例皆為 placeholder，請換成你自己的值）。

> English summary: A generic guide to onboarding a device to your own Tailscale tailnet. All examples are placeholders — never publish real invite links, hostnames, or tailnet IPs.

## ⚠️ 先講安全
- **邀請連結等同鑰匙**：不要把真實邀請連結、auth key、主機名或 tailnet IP 貼到公開 repo／文件／截圖。
- 本 repo 早期版本曾公開過這類資訊，現已改為通用範例；但**改文件不能止血**，舊邀請必須在 Tailscale Admin Console 撤銷/輪替，並檢查是否有陌生裝置。
- 建議開啟 device approval，並用 ACL 限制裝置可存取的範圍。

## 步驟（通用）
1. 在 [Tailscale Admin Console](https://login.tailscale.com/admin) 建立邀請或 auth key（一次性、短效期優先），透過私下管道給對方，不要公開張貼。
2. 新裝置安裝 Tailscale 後登入並接受邀請，裝置名稱用 `<device-name>` 這類可辨識但不洩漏資訊的命名。
3. 驗證連通：`tailscale status`、`tailscale ping <device-name>`（範例 placeholder）。
4. 在 Admin Console 確認裝置身分，必要時核准（device approval）並設定 ACL / tags。
5. 不再使用的邀請/auth key 立即撤銷；定期檢視裝置清單，移除陌生或閒置裝置。

## 常見問題
- 連不上：確認雙方都已登入同一 tailnet、裝置未被 ACL 擋下、`tailscale netcheck` 查看 NAT 狀態。
- 名稱解析：使用 MagicDNS 時以 `<device-name>.<your-tailnet>.ts.net` 形式存取（placeholder）。

授權 MIT，見 [LICENSE](LICENSE)；安全注意見 [SECURITY.md](SECURITY.md)。
