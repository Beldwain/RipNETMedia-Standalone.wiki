# Windows Standalone

RipNETMedia for a single Windows PC: one installer, no server to set up, no login.
Everything is done in your web browser through a local dashboard.

## Install

1. Run `RipNetMedia-Standalone-Setup.exe` (it asks for administrator permission).
   RipNetMedia is not yet code-signed, so the first time you run the installer
   (and the first time the app launches) Windows may show a blue **"Windows
   protected your PC"** screen. This is normal for a new app from a small
   publisher — click **More info**, then **Run anyway** to continue.
2. Read and accept the license agreement.
3. On the last page, tick **Open the dashboard now to continue setup**, or:
   find the RipNetMedia icon in your system tray near the clock (click the **^**
   arrow if it's hidden), right-click it, and choose **Open Dashboard**.

The dashboard runs on your own machine at `http://127.0.0.1:47899/` and is not
reachable from other computers. Upgrading keeps your data and settings.

**Start with Windows:** the tray app starts itself automatically when you log in,
so NAS copies can run in your session. The first time *you* (the logged-in user)
run the tray, it turns this on for your account. To change it, right-click the
tray icon and toggle **Start with Windows** — your choice is remembered, and the
app never turns it back on after you turn it off. If an administrator installs
RipNetMedia for you, autostart is set up for *your* account the first time you
run the tray, not the administrator's.

## First-run setup wizard

A plain, step-by-step wizard gets you ready for your first disc in about five minutes.
Every step has a **"Why do I need this?"** link if you want more detail, and Back/Next
buttons so you can take your time.

1. **Welcome** – what RipNetMedia does.
2. **Disc drive** – confirms your disc drive is detected.
3. **Ripping programs** – MakeMKV / HandBrake / cyanrip / FFmpeg (see below). Music CDs
   work right away; MakeMKV (for DVDs and Blu-rays) you install yourself.
4. **Where your media goes** – pick folders for your finished media. RipNetMedia lists the
   drives and network folders it can find (mapped network drives and Windows "Network
   Shortcuts" appear once the tray is running); you can also type a folder in. For each one,
   choose **what it holds** (Movies, TV shows or Music) and press **Test access** to check
   RipNetMedia can save there. You can add several, use a folder on this PC or a network
   share (NAS), and paths with spaces or `\\server\share` network paths all work.
5. **How to rip** – sensible defaults are pre-chosen: video quality, music format
   (**FLAC** = exact copy / **MP3** = smaller), which media player you use (Plex /
   Jellyfin-Emby / Other, which only affects how extra editions are named), and whether to
   **start ripping automatically when you insert a disc**.
6. **Disc information** – optional free API keys (TMDB, TheTVDB, OMDb, Discogs) and a
   MusicBrainz identifier, each with a link showing where to get it. Music CDs are identified
   with no key at all.
7. **Review** – a summary of every choice, with Edit links.
8. **All set** – finish and go to the dashboard.

You can change everything later under **Settings** and **NAS Paths**, and you can walk
through the wizard again any time with **Settings → Re-run setup** (your current choices are
kept and pre-filled — nothing is wiped).

**Automatic ripping:** if you leave *Start ripping automatically* on (the default), a disc
starts copying as soon as you insert it. If you turn it off, insert the disc and then press
**Check for New Media** on the Dashboard to start it.

Nothing is ripped until the wizard is finished. If a disc was already in the drive, press
**Check for New Media** on the Dashboard afterwards (or take the disc out and put it back).

## Ripping tools

| Tool | Needed for | Notes |
|---|---|---|
| **cyanrip** | Audio CDs | Included with RipNetMedia. Nothing to install. |
| **FFmpeg** | MP3 audio | Included with RipNetMedia. Converts the ripped FLAC files to MP3. |
| **MakeMKV** | DVD, Blu-ray, UHD | Install it yourself from makemkv.com (free beta key or paid license). |
| **HandBrake (CLI)** | Optional | Shrinks video files. Without it you keep the full-size MKV. |

The wizard and **Settings → Ripping Tools** show whether each program was found.
Installed programs are detected automatically (on any drive). If you need to point
to one, paste its path **or just its folder**; quote marks are fine. Changes apply to
the next disc — no restart.

## Ripping

- **Video discs:** insert a disc. If the title match is confident it starts automatically,
  otherwise the job waits in **Needs Review** for you to confirm the title on the Job page.
- **Audio CDs:** ripped to **FLAC** (lossless) by default, or **MP3** if you make the
  `Audio-MP3` profile the default (**Quality Profiles → Set as default**). CDs are always
  ripped to FLAC first; for MP3 each track is then converted (320 kbps by default), checked,
  and the FLAC removed. Files are tagged and saved as `Artist\Album\1 - Title.flac` (or `.mp3`).
- **Retry:** a failed or cancelled job has a **Retry** button (Jobs page and the job's page). If
  the rip had finished and only the copy to the NAS failed, it just copies again. Otherwise it
  reads the disc again -- put the disc back in the same drive first.
- If the service restarts in the middle of a job, that job is marked failed ("Interrupted");
  reinsert the disc or press **Retry**.
- Use the tray icon's **Rescan Drives** if a disc isn't noticed. It only checks real optical drives.

## Already in your library? (Duplicate Review)

Before anything is copied to your NAS, RipNetMedia checks whether the exact folder the disc
would go to (`Movie (Year)`, `Show (Year)\Season N`, `Artist\Album`) already holds media files.
For mapped drive letters (N:, S:, ...) the tray app does this check, so keep the tray running.
If something is found, nothing is copied: the tray shows **Already on your NAS** and the job
waits in **Duplicate Review** (the disc can come out; the rip waits in the working folder).
A disc that is already in your RipNetMedia library also lands there, before ripping.
On the job's page you can choose:

- **Save as Edition (keep both)** -- pick a suggestion (Director's Cut, Extended, Live,
  Deluxe Edition, Enhanced, ...) or type your own name. The preview shows exactly where it
  will be saved, e.g. `Iggy Pop\Lust for Life (Live)`. That new place is checked too. For
  music the album name inside the files gets the edition as well, so your music server lists
  it as a separate album.
- **Rip Anyway / Copy Anyway** -- use the existing folder (files with the same name are overwritten).
- **Replace Existing** -- shows the exact list of files that will be deleted, then copies this rip.
  Only those files are removed; anything added since, other albums and artwork are left alone.
- **Cancel Job** -- nothing is copied; the ripped files stay in the working folder and **Retry**
  can copy them later. (Later you can tidy those up with **Cleanup** on the Jobs page -- tick the
  box to also delete the working folders of cancelled "already on the NAS" jobs.)

Disc 2 of a multi-disc album is not a duplicate of disc 1.

**Settings → Media Server** decides how editions are named, so your media server shows them properly:

| Media server | Movie edition |
|---|---|
| Generic (Kodi / none, default) | `Movie (2001) - Director's Cut\Movie (2001) - Director's Cut.mkv` |
| Plex | `Movie (2001) {edition-Director's Cut}\Movie (2001) {edition-Director's Cut}.mkv` |
| Jellyfin / Emby | `Movie (2001)\Movie (2001) - Director's Cut.mkv` (versions share the folder) |

Albums always become `Album (Live)` and TV shows `Show (Year) [Enhanced]`. Normal names never change.
Music servers group albums by the tags inside the files, which still name the original album --
if both versions show as one album, edit the album tag of the new one.

## Back up your settings

Open **Settings** and use the two buttons at the top:

- **Export settings** downloads a `.json` file with your configuration — API keys, tool paths, audio
  and naming settings, NAS paths and quality profiles — so you can restore it after reinstalling or
  rebuilding the database. It does **not** include your job history or library.
- **Import settings** reads that file back. You can **Merge** (update and add, keeping everything
  else) or **Replace** (also remove NAS paths/profiles that aren't in the file and aren't used by a
  job). You'll see a summary of what changed.

⚠ The exported file contains your **secret API keys in plain text**. Keep it private — don't email it
or attach it to a bug report. For bug reports, use **Download diagnostics** instead (see below).

## About and Licensing

- **About** (nav) shows the version, where your data and logs live, your system info, the status of
  the ripping tools, and a **Download diagnostics** button that saves a `.zip` for bug reports
  (service logs, system info, tool versions, recent job status, and your configuration **with the API
  keys removed**). No keys or tokens are in this file.
- **Licensing** (nav) shows the RipNetMedia license agreement and the licenses of the third-party
  tools and metadata services it uses (cyanrip, FFmpeg, MakeMKV, HandBrake, TMDB, TheTVDB, OMDb,
  MusicBrainz, Discogs).

The first time you open the dashboard you'll see a short disclaimer about personal-backup-only use;
click **I understand** to dismiss it (it won't show again for this install).

## Troubleshooting

- **Tray icon missing:** click the **^** in the taskbar; or start RipNetMedia from the Start menu.
- **"MakeMKV was not found":** install MakeMKV, then check **Settings → Ripping Tools**.
- **"MakeMKV's beta key has expired or is missing":** get the current key from the MakeMKV
  forum (https://forum.makemkv.com/forum/viewtopic.php?t=1053), enter it in MakeMKV
  (Help > Register), then press **Retry**.
- **NAS folder given as just a drive letter** (`S:`) is now treated as the root of that drive (`S:\`).
- **Jobs stuck in the list:** open the job and press **Cancel**.
- **Logs:** `%ProgramData%\RipNetMedia\logs\`.

Developers: see [`README.md`](../README.md).
