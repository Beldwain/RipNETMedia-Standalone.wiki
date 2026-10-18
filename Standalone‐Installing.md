# Installing RipNETMedia (Standalone)

This page gets RipNETMedia onto your Windows PC. It takes about five minutes and
you do not need to be technical. If a step looks different on your screen, that is
usually fine — just follow the words on the buttons.

> **New here?** RipNETMedia Standalone is the single-PC version: one installer, no
> server to set up, and no login. You do everything in your web browser through a
> dashboard that runs on your own computer.

## 1. Download the installer

Download **`RipNetMedia-Standalone-Setup.exe`** from the official download page.

> ⚠ *To confirm: the exact download page/URL.* Always download from the official
> page — never from a mirror or a link someone sends you.

## 2. Run the installer

Double-click the file you downloaded. Windows will ask for administrator permission
(click **Yes**) so RipNETMedia can install its background helper.

### "Windows protected your PC" — this is expected

RipNETMedia is a new app from a small publisher and is **not code-signed yet**, so
the first time you run the installer (and the first time the app starts) Windows may
show a blue box that says **"Windows protected your PC"**. This is normal and safe —
Windows shows it for any brand-new program it has not seen many times before.

To continue:

1. Click the small **More info** link.
2. Click the **Run anyway** button that appears.

> *[Screenshot: user to capture during install — the blue "Windows protected your
> PC" box with "More info" and "Run anyway". See the shot list at the bottom of
> this page.]*

If you do not see this screen at all, nothing is wrong — just carry on.

## 3. Accept the license

The installer shows the **license agreement** (the "EULA"). In plain words it says:
RipNETMedia is **free for your own personal use**, you may **not** share or resell
it, and you are responsible for using it legally where you live. Read it, then tick
**I accept** and click **Next** to continue.

## 4. Choose where to install and finish

Accept the suggested folder (or pick your own) and click **Install**. When it is
done, the last page tells you how to open the dashboard. Tick **Open the dashboard
now** if that option is shown, then click **Finish**.

> *[Screenshot: user to capture during install — the installer Finish page.]*

## 5. Find the tray icon (near the clock)

RipNETMedia runs quietly in the background. Its little icon lives in the **system
tray**, at the bottom-right of your screen next to the clock.

- If you do not see it, click the small **^** (up-arrow) next to the clock to show
  hidden icons.
- **Right-click** the RipNETMedia icon and choose **Open Dashboard**.

> *[Screenshot: user to capture — the tray icon and its right-click menu (Open
> Dashboard, Rescan Drives, Start with Windows).]*

## 6. Open the dashboard

The dashboard opens in your web browser at:

```
http://127.0.0.1:47899/
```

This address is **only reachable on your own computer** — other people on your
network cannot see it. You can bookmark it.

The very first time it opens you will see a short **"Before you start"** reminder
that RipNETMedia is for personal backups of discs you own. Read it and click
**I understand**.

![First-run disclaimer on the dashboard](https://github.com/user-attachments/assets/1ac627a2-f394-4fd7-baf6-51c398fbc509)

After that, the first-time setup wizard begins — see
**[First-time setup](/Beldwain/RipNETMedia-Standalone/wiki/Standalone‐First‐Time‐Setup)**.

## "Start with Windows"

So that finished rips can be saved to a network folder (NAS), the tray app needs to
be running when you are logged in. RipNETMedia turns this on for you automatically
the first time you run the tray. To change it, right-click the tray icon and toggle
**Start with Windows**. Your choice is remembered, and the app never turns it back
on after you turn it off.

---

## Shot list — screenshots to add during a real install

TODO Still: Capture these images and drop the files into
`wiki/images/` with the names below:

| Save as | What to capture |
|---|---|
| `images/install-smartscreen.jpg` | The blue **"Windows protected your PC"** box, ideally after clicking **More info** so **Run anyway** is visible. |
| `images/install-license.jpg` | The installer's **license** page (EULA, with the accept tick box). |
| `images/install-finish.jpg` | The installer's **Finish** page. |
| `images/tray-icon.jpg` | The **tray icon** near the clock, with its **right-click menu** open (Open Dashboard / Rescan Drives / Start with Windows). |

.
