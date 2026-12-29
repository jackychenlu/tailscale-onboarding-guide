<div align="center">

<h1>Tailscale 快速加入指南 🚀</h1>

<p align="center">
  <img src="https://img.shields.io/badge/%E6%AD%A5%E9%A9%9F-5%20%E5%80%8B-2f6feb?style=for-the-badge" alt="步驟: 5 個">
  <img src="https://img.shields.io/badge/%E7%B3%BB%E7%B5%B1-Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-30363d?style=for-the-badge" alt="系統: Windows · macOS · Linux">
  <img src="https://img.shields.io/badge/%E7%AF%84%E4%BE%8B-%E9%83%BD%E6%98%AF%E4%BB%A3%E8%99%9F-2c7a4b?style=for-the-badge" alt="範例: 都是代號">
</p>

<h3><a href="README.en.md">English</a> | 繁體中文</h3>

照著五個步驟，<b>加入我分享的 Tailscale 網路</b>，並確認連到對的設備。

<br>

![五個步驟：點邀請連結並登入、填問卷、安裝並登入 App、核對設備的 IP、不對的話手動修改](docs/steps.png)

</div>

> [!IMPORTANT]
> 這份文件是公開的，所以邀請連結、設備名稱和 IP 都用代號。**真正的值會私下傳給你**，請先拿到這三樣再開始。

| 代號 | 是什麼 | 長得像這樣 |
| :-- | :-- | :-- |
| `<INVITE_LINK>` | 你的專屬邀請連結，有效期 30 天 | `https://login.tailscale.com/…` |
| `<MACHINE_NAME>` | 要連的設備名稱 | `desktop-example` |
| `<MACHINE_IP>` | 那台設備的 IPv4 | `100.x.y.z` |

## 完成後會怎樣 🎯

- [x] 你的電腦加入同一個 Tailscale 網路
- [x] 在控制台看得到 `<MACHINE_NAME>`
- [x] 它的 IPv4 顯示為 `<MACHINE_IP>`，可以開始使用上面的服務

![加入後的樣子：你的電腦和分享的設備透過加密連線相通，其他人連不到](docs/network.png)

## 事前準備 📦

| 需要 | 用途 |
| :-- | :-- |
| Google 或 GitHub 帳號 | 登入 Tailscale |
| Windows、macOS 或 Linux 電腦 | 安裝 Tailscale App |
| 上面三個代號的真正內容 | 加入和核對 |

> [!CAUTION]
> 請勿跳過任何網頁引導步驟（問卷與下載），否則會導致設備無法正確與你的帳號關聯。

## 五個步驟 🧭

### 1. 點擊邀請與登入

打開私下收到的 `<INVITE_LINK>`，用 **Google** 或 **GitHub** 帳號登入最快。

### 2. 填寫初始問卷

登入後，系統會跳出第一頁問卷，請隨意填寫（例如選擇 Personal Use）並提交。

> [!TIP]
> 這是 Tailscale 的必要流程。若不提交問卷，系統將無法將你導向後續的設備管理與下載頁面。

### 3. 安裝與啟動

提交問卷後，網頁會導向 **Download Tailscale** 下載頁面。

1. **手動下載**：下載對應你系統（Windows／macOS／Linux）的安裝檔並安裝。
2. **本機登入**：安裝完成後，開啟電腦上的 Tailscale App，點擊 **Log in**。
3. **完成關聯**：瀏覽器彈出「Success」視窗後，代表你的電腦已成功接入網路。

### 4. 核對設備與 IP

打開 [Tailscale 的 Machines 控制台](https://login.tailscale.com/admin/machines)：

1. 在列表中找到 **MACHINE** 名稱為 `<MACHINE_NAME>` 的設備。
2. 查看該設備旁邊的 **ADDRESSES** 欄位。
3. 顯示 `<MACHINE_IP>` 就完成了 ✅。如果是其他地址，請做第 5 步。

### 5. 手動修改 IP（不對才需要）

1. 在 `<MACHINE_NAME>` 那一列最右側點擊 **「...」**。
2. 在選單中點擊 **「Edit machine IPv4...」**。
3. 將 **Machine IP** 改為 `<MACHINE_IP>`。
4. 點擊右下角藍色按鈕 **「Update IP」**，再回到第 4 步確認一次。

## 常見問題 🤔

### ❓ 邀請連結打不開或說已過期

連結的有效期是 30 天，請跟分享的人要一個新的。

### ❓ 找不到 ADDRESSES

請確認你在 [Machines 列表頁面](https://login.tailscale.com/admin/machines)。

### ❓ 沒辦法修改 IP

請確認你是透過邀請連結加入這個網路，而不是在自己的個人網路裡。

### ❓ IP 存不了

請確認你的帳號裡沒有其他設備占用 `<MACHINE_IP>`。

## 給維護這份文件的人 🔒

不要把真正的邀請連結、IP 或設備名稱寫進來，這些請私下傳。這份文件的規則在 [CONTRIBUTING.md](CONTRIBUTING.md)，安全問題請看 [SECURITY.md](SECURITY.md)。

## 使用範圍 📝

這份文件公開是為了讓受邀的人加入伺服器，不是開源專案，沒有提供重製、修改或散布的授權。
