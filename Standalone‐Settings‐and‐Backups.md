# Your settings & backups

Everything you chose during setup lives on the **Settings** page, and you can change
it any time. This page covers the things most people need.

![The top of the Settings page: Re-run setup, Export / Import settings](https://github.com/user-attachments/assets/29726f46-09d0-435e-a8de-4ac64e360214)

## Back up your settings (do this before rebuilding)

At the top of **Settings** are two buttons. Use them to save and restore your
configuration — handy before reinstalling or if you ever rebuild the database.

- **Export settings** downloads a small `.json` file with your configuration: your
  API keys, tool paths, audio and naming settings, your NAS paths and your quality
  profiles. It does **not** include your job history or your library list.
- **Import settings…** reads that file back. You can **Merge** (update and add,
  keeping everything else) or **Replace** (also remove NAS paths/profiles that aren't
  in the file and aren't used by a job). You'll see a summary of what changed.

> ⚠ **The exported file contains your secret API keys in plain text.** Keep it
> private — do **not** email it or attach it to a bug report. For bug reports, use
> **Download diagnostics** on the About page instead (that version hides your keys).

**Tip:** Export your settings once now, and again whenever you change keys or folders.
Keep the file somewhere safe. It is the quickest way to get back up and running after
a fresh install.

## Re-run the setup wizard

Want to walk through setup again — for example to add a new folder or change the
music format? Click **Re-run setup** (top right of Settings). The wizard reopens with
all your current choices filled in. **Nothing is wiped** — you just step through and
change what you like.

## Media-server naming

Under **Settings → Media Server** you choose how a *second edition* of a title is
named so your media player shows it properly:

| Media server | Movie edition example |
|---|---|
| Generic (Kodi / none, the default) | `Movie (2001) - Director's Cut\Movie (2001) - Director's Cut.mkv` |
| Plex | `Movie (2001) {edition-Director's Cut}\Movie (2001) {edition-Director's Cut}.mkv` |
| Jellyfin / Emby | `Movie (2001)\Movie (2001) - Director's Cut.mkv` (versions share the folder) |

Albums always become `Album (Live)` and TV shows `Show (Year) [Enhanced]`. **Normal
names never change** — this only affects editions.

## Ripping tools and paths

Further down **Settings → Ripping Tools** shows whether **MakeMKV**, **HandBrake**,
**cyanrip** and **FFmpeg** were found. Installed programs are detected automatically.
If you need to point to one, paste its path **or just its folder** — quote marks are
fine. Changes apply to the **next** disc; no restart needed.

## About the MakeMKV key (for DVDs and Blu-rays)

MakeMKV is a separate program you install yourself, and its license key lives **in
MakeMKV**, not in RipNETMedia. MakeMKV is free to use with a **beta key**, but that
beta key **expires every month or two** and must be refreshed:

1. Go to **https://www.makemkv.com/** and open the forum post with the current key
   (`https://forum.makemkv.com/forum/viewtopic.php?t=1053`).
2. Copy the latest beta key.
3. In MakeMKV, open **Help → Register** and paste it in.

If a video rip fails with a message about an expired or missing key, this is the fix —
then press **Retry** on the job in RipNETMedia. See
**[Fixing problems](Standalone-Troubleshooting)**.

## Other settings

The rest of the Settings page lists advanced options (cache timings, folder template,
retry counts and so on). The defaults are sensible — you can leave them alone unless a
specific instruction tells you to change one.
