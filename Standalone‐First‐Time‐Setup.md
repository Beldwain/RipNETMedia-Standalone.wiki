# First-time setup

The first time you open the dashboard, a friendly **8-step wizard** gets you ready
for your first disc. It takes about five minutes. Every step has a **"Why do I need
this?"** link you can click for more detail, and **Back / Next** buttons so you can
take your time.

Nothing is ripped until you finish the wizard, so you can relax and read.

> You can change anything later from **Settings**, and you can run the whole wizard
> again any time (**Settings → Re-run setup**) — your choices are kept and filled in
> for you.

---

## Step 1 — Welcome

A quick hello and a reminder of what RipNETMedia does: it turns your DVDs, Blu-rays
and music CDs into tidy digital files on your computer or home network.

Click **Get started**.

![Wizard step 1 – Welcome](<img width="620" height="840" alt="wizard-1-welcome" src="https://github.com/user-attachments/assets/29f7a259-3fbf-463a-b48d-8e5bdfc3de59" />)
<img width="620" height="840" alt="wizard-1-welcome" src="https://github.com/user-attachments/assets/29f7a259-3fbf-463a-b48d-8e5bdfc3de59" />


---

## Step 2 — Disc drive

RipNETMedia checks that your computer can see a disc drive and lists what it found,
for example **Disc drive (F:)**. There is nothing to set up here.

If it says no drive was found and you use an **external USB drive**, plug it in,
switch it on, and click **Re-check**. You can still finish setup without one and add
a drive later.


![Wizard step 2 – Disc drive](images/wizard-2-disc-drive.jpg)
<img width="620" height="840" alt="wizard-2-disc-drive" src="https://github.com/user-attachments/assets/383ece1f-cafd-469d-9a91-621be3a10d71" />

Click **Next**.

---

## Step 3 — Ripping programs

RipNETMedia uses a few small helper programs. The screen shows which ones were found.

- **cyanrip** and **FFmpeg** — the music-CD ripper and the MP3 converter. These are
  **Included** with RipNETMedia, so **music CDs work right away** with nothing to
  install.
- **MakeMKV** — needed only for **DVDs and Blu-rays**. Its licence does not let us
  include it, so you install it yourself. It is free to use during its beta (see the
  note about the beta key in **[Fixing problems](Standalone-Troubleshooting)**), or
  you can buy a licence. Download it from **https://www.makemkv.com/**.
- **HandBrake** — optional. It makes video files smaller. Without it you simply keep
  the full-size video. Download from **https://handbrake.fr/** if you want it.

Anything already installed is found automatically, on any drive. If a program shows
**Not found**, use its **Download** button, install it, then click **Re-check**.

![Wizard step 3 – Ripping programs](images/wizard-3-ripping-programs.jpg)
<img width="620" height="840" alt="wizard-3-ripping-programs" src="https://github.com/user-attachments/assets/1814493e-7afc-4c86-9d16-d1d6d3d3ca2e" />

Click **Next**.

---

## Step 4 — Where your media goes

Tell RipNETMedia where to save finished movies, TV shows and music. You can use a
folder on **this PC** or a shared folder on your **network (NAS)**.

RipNETMedia lists folders it found. Mapped **network drives** (like `S:`) and Windows
**"Network Shortcuts"** appear once the tray app is running. You can also type a
folder in, such as `D:\Media\Movies` or `\\nas\movies` — paths with spaces and
`\\server\share` network paths all work.

For each place you add:

1. Pick it from the list, or type the folder in the **Folder** box.
2. Choose **what goes here** — **Movies**, **TV shows** or **Music**.
3. (Optional) give it a **Name**.
4. Click **Test access** to check RipNETMedia can reach it and save there. A green
   tick means you are good to go.
5. Click **Add this destination**.

You can add several (for example one for Movies, one for TV, one for Music). Adding
at least one is recommended, but you can **Skip for now** and add it later from the
**NAS Paths** page.

![Wizard step 4 – Where media goes, with a destination added and tested](images/wizard-4-destinations.jpg)
<img width="620" height="840" alt="wizard-4-destinations" src="https://github.com/user-attachments/assets/8303464e-1058-45e6-8d26-0a76b4017f52" />

Click **Next**.

---

## Step 5 — How to rip

Sensible defaults are already chosen — change them only if you want to.

- **Video quality (movies & TV)** — higher quality looks better but makes bigger
  files. The default is fine for most TVs.
- **Music format** — **FLAC** is an exact, lossless copy (best sound, larger files).
  **MP3** is much smaller and plays on practically anything. You can change this per
  rip later too.
- **Which media player do you use?** — **Plex**, **Jellyfin / Emby**, or **Other /
  not sure**. This only changes how a *second version* ("edition") of the same movie
  is named — ordinary names work everywhere, so leave it on **Other** if unsure.
- **Start ripping automatically when I insert a disc** — leave this **on** for the
  simplest experience (pop a disc in and it just works). Turn it **off** if you would
  rather press a button to start each rip.

![Wizard step 5 – How to rip](images/wizard-5-how-to-rip.jpg)
<img width="620" height="840" alt="wizard-5-how-to-rip" src="https://github.com/user-attachments/assets/64c012bd-8e1d-4a45-b9dc-b7774efe2cf8" />

Click **Next**.

---

## Step 6 — Disc information (optional keys)

To fetch titles, cover art and details, RipNETMedia can use a few free online
databases. **These are all optional** — **music CDs are identified with no key at
all.** Adding a free key improves movie and TV matching.

Each source has a **"How to get this key"** link that opens the right page:

- **TMDB** — the main source for movies and TV. A free key takes a couple of minutes:
  open the link, sign up, and copy your **v3 API key**. (`https://www.themoviedb.org/settings/api`)
- **TheTVDB** — extra detail for TV series. (`https://thetvdb.com/`)
- **OMDb** — a backup for movie matching. (`https://www.omdbapi.com/apikey.aspx`)
- **MusicBrainz** — for music CDs; works with **no key**. It asks for an *identifier*
  that includes your email (for example `RipNETMedia/1.0 (you@example.com)`) so they
  can contact you if there is ever a problem with your requests.
- **Discogs** — extra detail for music and vinyl. (`https://www.discogs.com/settings/developers`)

Paste in any keys you have, then click **Save and continue** — or **Skip for now**
and add them later from **Settings**.

![Wizard step 6 – Disc information](images/wizard-6-disc-information.jpg)
<img width="620" height="840" alt="wizard-6-disc-information" src="https://github.com/user-attachments/assets/99e7cf54-2022-4372-82e2-8a91440da5ed" />

---

## Step 7 — Review

A plain summary of every choice you made, with an **Edit** link beside each one so
you can jump back and change anything. When it looks right, click
**Looks good — finish**.

![Wizard step 7 – Review](images/wizard-7-review.jpg)
<img width="620" height="840" alt="wizard-7-review" src="https://github.com/user-attachments/assets/1d03a3b0-99ec-421e-b262-c552ae85f1d9" />

---

## Step 8 — All set

You are ready. Click **Go to the dashboard**.

- If you left **automatic ripping on**, just insert a disc to start.
- If you turned it **off**, insert the disc and then press **Check for New Media** on
  the dashboard.
- A disc that was already in the drive won't start until you do one of those.

![Wizard step 8 – All set](images/wizard-8-all-set.jpg)
<img width="620" height="840" alt="wizard-8-all-set" src="https://github.com/user-attachments/assets/46dd1ae7-500d-450a-9420-4a8d0ed8e60f" />

Next: **[Ripping your first disc](Standalone-Ripping-Your-First-Disc)**.

