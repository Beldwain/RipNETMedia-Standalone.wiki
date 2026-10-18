# Fixing problems (troubleshooting)

Most problems have a simple fix. Find the one that matches below. If you get stuck,
see **Download diagnostics** at the end — it makes a file that helps with bug reports.

## The dashboard won't open / the service isn't running

The dashboard lives at `http://127.0.0.1:47899/` and is served by a background
Windows **service**. If the page won't load:

1. Make sure you typed the address exactly, including `http://`.
2. Find the RipNETMedia **tray icon** near the clock (click the **^** if hidden),
   right-click it and choose **Open Dashboard**.
3. If that doesn't work, restart your PC — the service is set to start automatically
   with Windows.

## No disc detected

- Give the drive a few seconds to spin up after inserting a disc.
- Right-click the tray icon and choose **Rescan Drives** (it only checks real optical
  drives).
- On the dashboard, click **Check for New Media**.
- If you turned **automatic ripping off** during setup, this is expected — you must
  press **Check for New Media** to start each disc.
- A disc that was already in the drive when you finished setup won't start on its own;
  take it out and reinsert it, or press **Check for New Media**.

## "MakeMKV was not found"

MakeMKV is needed for DVDs and Blu-rays (not for music CDs). Install it from
**https://www.makemkv.com/**, then open **Settings → Ripping Tools** and click
**Re-check**.

## "MakeMKV's beta key has expired or is missing"

MakeMKV's free **beta key expires every month or two**. To refresh it:

1. Go to **https://www.makemkv.com/** and open the current-key forum post
   (`https://forum.makemkv.com/forum/viewtopic.php?t=1053`).
2. Copy the latest beta key.
3. In **MakeMKV → Help → Register**, paste it in.
4. Back in RipNETMedia, open the failed job and press **Retry**.

(Audio CDs don't use MakeMKV, so they keep working even if the key has expired.)

## A job is stuck in "Waiting to copy to NAS"

When your media saves to a **network drive** (like `S:`), the copy is done by the
RipNETMedia **tray** app running in your session — the background service can't see
network drive letters on its own. A job waits in this state until the tray is
running. To fix it:

1. Make sure the RipNETMedia **tray icon** is showing near the clock. If not, start
   RipNETMedia from the **Start menu**.
2. Right-click the tray icon and check **Start with Windows** is turned on, so it's
   always there after you log in.
3. The waiting job will copy on its own once the tray is up — no need to restart it.

> If the job is in **Duplicate Review** rather than "waiting to copy", that's a
> different thing — open the job and make a choice (see
> **[Ripping your first disc](Standalone-Ripping-Your-First-Disc)**).

## A job failed or says "Interrupted"

- Open the job and read the message at the top — it usually says what went wrong.
- Press **Retry**. If the rip had finished and only the copy failed, it just copies
  again. Otherwise it reads the disc again — **put the disc back in the same drive
  first**.
- "Interrupted (the service restarted)" means the PC or service restarted mid-job.
  Reinsert the disc and press **Retry**.

## A folder was given as just a drive letter

If you typed a NAS folder as just `S:`, RipNETMedia treats it as the **root** of that
drive (`S:\`). That's usually what you want.

## Jobs cluttering the list

On the **Jobs** page, **Cleanup Failed/Cancelled Jobs** removes failed and cancelled
job records (it never removes jobs that are in your library). There's an optional tick
box to also delete the left-over working folders of jobs you cancelled during a NAS
Duplicate Review (those files are already on your NAS).

## Download diagnostics (for bug reports)

If you need to report a problem, go to **About** (left menu) and click **Download
diagnostics**. This saves a `.zip` with your service logs, system info, tool versions
and recent job status, plus your configuration **with the API keys removed**. It
contains **no keys or tokens**, so it's safe to attach to a bug report.

![The About page with Download diagnostics](https://github.com/user-attachments/assets/f7e7128b-cc6a-4172-9c73-ed32f8f4a026)

## Where the logs live

If someone asks for the raw logs, they're in:

```
%ProgramData%\RipNetMedia\logs\
```

(Paste that into the File Explorer address bar to open the folder.)

## Handy facts (from the About page)

The **About** page shows your version, where your data and logs live, your system
info, and the status of each ripping tool — useful to check before asking for help.

![The About page](https://github.com/user-attachments/assets/54ff7b3e-b847-4c9d-a3fe-cd57b5323659)

