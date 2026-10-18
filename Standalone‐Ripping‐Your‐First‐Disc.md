# Ripping your first disc

Setup done? Great — let's copy a disc.

## 1. Insert the disc

Put a DVD, Blu-ray or music CD into your drive.

- If you left **automatic ripping on** during setup, RipNETMedia starts on its own.
- If you turned it **off**, open the dashboard and click **Check for New Media**.

> A disc that was already in the drive when you finished setup won't start by itself.
> Press **Check for New Media**, or take the disc out and put it back in.

![The dashboard with the Check for New Media button](https://github.com/user-attachments/assets/6c2c1729-7e08-41ec-84ff-73505238c684)

## 2. Watch the job

The **Dashboard** shows what is happening. The tiles across the top count your jobs
(**Active**, **Pending**, **Needs Review**, **Done Today**, **Failed Today**), and
**Active Jobs** shows the disc currently being worked on, with a progress bar.

Click **Jobs** (left menu) to see every job, or click a job to open its own page with
full details and a log.

![The Jobs list](https://github.com/user-attachments/assets/336b045a-f8d7-427e-9d63-5f4afd5dea16)

What happens behind the scenes, in order: RipNETMedia identifies the disc, looks up
its title and artwork, rips it, tidies and names the files, and finally copies them
to the folder you chose.

- **Music CDs** are ripped to **FLAC** (or **MP3** if you chose that), tagged, and
  saved as `Artist\Album\1 - Title.flac` (or `.mp3`).
- **Movies and TV** usually start automatically when the match is confident. If
  RipNETMedia is not sure which title it is, the job waits in **Needs Review** so you
  can confirm it on the job's page — nothing is lost.

## 3. Where your files end up

When a job finishes it shows as **Done**, and the finished files are in the
destination folder you set up (for example your **Movies** folder or your NAS). They
are named the way your media player expects, so Plex, Jellyfin, Kodi and friends pick
them up.

> **Note about the tray and network folders.** If you save to a mapped network drive
> (like `S:`), the copy to that drive is done by the RipNETMedia **tray** app running
> in your session. Keep the tray running (it starts with Windows by default). A job
> will wait patiently in **"Waiting to copy…"** until the tray is up — see
> **[Fixing problems](Standalone-Troubleshooting)** if one seems stuck.

## Already in your library? — Duplicate Review

Before anything is copied, RipNETMedia checks whether the exact folder this disc
would go to already contains media — for example `The Matrix (1999)` for a movie,
`Show (Year)\Season 1` for TV, or `Artist\Album` for music. If it finds something,
**nothing is copied**: the tray shows **"Already on your NAS"** and the job waits in
**Duplicate Review**. The disc can come out — your ripped files wait safely in the
working folder until you decide.

Open the job to choose what to do:

![A job in Duplicate Review](https://github.com/user-attachments/assets/c415b583-5c30-413d-9b5c-6160ad0bd77f)

- **Copy Anyway** (shown as **Rip Anyway** if the disc hasn't been ripped yet) — use
  the existing folder. Files with the **same name** are overwritten.
- **Replace Existing** — first shows you the **exact list of files** that will be
  deleted, then copies this rip in their place. **Only those files are removed** —
  anything added since, other albums, and artwork are left alone. (There is no
  recycle bin on a network share, so this cannot be undone — hence the confirmation.)

  ![The Replace confirmation showing exactly what will be deleted](https://github.com/user-attachments/assets/23e19953-7c40-40bf-ad87-e2ce7966d2a4)

- **Save as Edition (keep both)** — keep what is already there **and** save this disc
  under its own name. Pick a suggestion (Director's Cut, Extended, Theatrical,
  Unrated, Remastered, Special Edition, 4K…) or type your own, for example
  `Live at Wembley`. The new place is checked too. For music, the album name inside
  the files gets the edition as well, so your music server lists it as a separate
  album. (How editions are named depends on your **Settings → Media Server** choice —
  see **[Your settings & backups](Standalone-Settings-and-Backups)**.)

- **Cancel Job** — nothing is copied; the ripped files stay in the working folder, and
  you can **Retry** the copy later. (You can tidy up left-over working folders with
  **Cleanup** on the Jobs page.)

> Disc 2 of a multi-disc album is **not** treated as a duplicate of disc 1.

That's it — your first disc is in your library. Insert the next one!
