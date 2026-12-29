<div align="center">

<h1>Tailscale quick join guide 🚀</h1>

<p align="center">
  <img src="https://img.shields.io/badge/steps-5-2f6feb?style=for-the-badge" alt="steps: 5">
  <img src="https://img.shields.io/badge/systems-Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-30363d?style=for-the-badge" alt="systems: Windows · macOS · Linux">
  <img src="https://img.shields.io/badge/examples-placeholders%20only-2c7a4b?style=for-the-badge" alt="examples: placeholders only">
</p>

<h3>English | <a href="README.md">繁體中文</a></h3>

Follow five steps to <b>join the Tailscale network I share</b>, and check that you reached the right machine.

</div>

```mermaid
flowchart LR
    A["<b>1. Open the invite</b><br>Sign in with<br>Google or GitHub"] --> B["<b>2. Fill in the survey</b><br>Any answer will do,<br>but submit it"]
    B --> C["<b>3. Install the app</b><br>Download, install,<br>click Log in"]
    C --> D["<b>4. Check the IP</b><br>Find the machine's IPv4<br>in the admin console"]
    D -.-> E["<b>5. Edit it by hand</b><br>Only if the IP<br>is wrong"]
```

> [!IMPORTANT]
> This guide is public, so the invite link, machine name and IP are all placeholders. **The real values will be sent to you privately.** Make sure you have all three before you start.

| Placeholder | What it is | What it looks like |
| :-- | :-- | :-- |
| `<INVITE_LINK>` | Your own invite link, valid for 30 days | `https://login.tailscale.com/…` |
| `<MACHINE_NAME>` | The name of the machine to connect to | `desktop-example` |
| `<MACHINE_IP>` | That machine's IPv4 | `100.x.y.z` |

## What you end up with 🎯

- [x] Your computer is on the same Tailscale network
- [x] You can see `<MACHINE_NAME>` in the admin console
- [x] Its IPv4 shows as `<MACHINE_IP>`, and you can start using the services on it

```mermaid
flowchart LR
    subgraph net ["The shared Tailscale network"]
        direction LR
        you["<b>Your computer</b><br>App installed and signed in"] <-- "encrypted connection" --> machine["<b>&lt;MACHINE_NAME&gt;</b><br>IPv4 is &lt;MACHINE_IP&gt;"]
    end
    other["Anyone who hasn't joined"] -. "can't reach the machines<br>on the network" .-x net
```

## Before you start 📦

| You need | What for |
| :-- | :-- |
| A Google or GitHub account | Signing in to Tailscale |
| A Windows, macOS or Linux computer | Installing the Tailscale app |
| The real values of the three placeholders above | Joining and checking |

> [!CAUTION]
> Don't skip any of the pages you are guided through (the survey and the download). If you do, your computer may not be linked to your account properly.

## The five steps 🧭

### 1. Open the invite and sign in

Open the `<INVITE_LINK>` you received privately. Signing in with a **Google** or **GitHub** account is fastest.

### 2. Fill in the survey

After you sign in, a short survey appears. Answer it however you like (Personal Use, for example) and submit it.

> [!TIP]
> Tailscale requires this step. Until you submit the survey, it won't take you on to the machine list and download pages.

### 3. Install and start the app

After the survey you are taken to the **Download Tailscale** page.

1. **Download it**: get the installer for your system (Windows, macOS or Linux) and install it.
2. **Sign in on your computer**: open the Tailscale app and click **Log in**.
3. **Finish linking**: when the browser shows "Success", your computer is on the network.

### 4. Check the machine and its IP

Open the [Machines page of the Tailscale admin console](https://login.tailscale.com/admin/machines):

1. In the list, find the machine whose **MACHINE** name is `<MACHINE_NAME>`.
2. Look at its **ADDRESSES** column.
3. If it shows `<MACHINE_IP>`, you're done ✅. If it shows a different address, go to step 5.

### 5. Edit the IP by hand (only if it's wrong)

1. On the `<MACHINE_NAME>` row, click **"..."** at the far right.
2. In the menu, click **"Edit machine IPv4..."**.
3. Change **Machine IP** to `<MACHINE_IP>`.
4. Click the blue **"Update IP"** button at the bottom right, then go back to step 4 and check again.

## FAQ 🤔

### ❓ The invite link won't open, or says it has expired

Links are valid for 30 days. Ask the person who shared it for a new one.

### ❓ I can't find ADDRESSES

Make sure you are on the [Machines page](https://login.tailscale.com/admin/machines).

### ❓ I can't edit the IP

Make sure you joined this network through the invite link, and aren't looking at your own personal network.

### ❓ The IP won't save

Make sure no other machine in your account is already using `<MACHINE_IP>`.

## For whoever maintains this guide 🔒

Never put a real invite link, IP or machine name in here. Send those privately. The rules for this guide are in [CONTRIBUTING.md](CONTRIBUTING.md), and security matters are covered in [SECURITY.md](SECURITY.md). Both are mostly in Chinese.

## Terms of use 📝

This guide is public so that invited people can join the server. It is not an open source project, and no licence is given to copy, modify or redistribute it.
