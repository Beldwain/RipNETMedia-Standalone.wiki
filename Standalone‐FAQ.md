# Frequently asked questions

### Is this legal?

RipNETMedia is intended for making **personal backup copies of discs you legally
own**. Copyright and anti-circumvention laws differ by country — in some places (for
example the United States under the DMCA) bypassing a disc's copy protection may be
illegal even for personal use. **You are responsible for making sure your use is
lawful where you live.** Please don't use RipNETMedia to share, sell, or distribute
copies of copyrighted media. (The full wording is on the **Licensing** page in the
app.)

### Does it cost money?

RipNETMedia Standalone is **free for your own personal, non-commercial use** on
computers you own or control. **Business or commercial use needs a separate written
license.** You also may **not** copy, resell, re-host or redistribute RipNETMedia
itself — please point others to the official download page instead.

### What about the ripping tools — are those free?

- **cyanrip** and **FFmpeg** are included free and handle audio CDs and MP3
  conversion.
- **MakeMKV** (for DVDs and Blu-rays) is a separate program you install yourself. It's
  free to use with a beta key that you refresh every month or two, or you can buy a
  licence. See **[Your settings & backups](/Beldwain/RipNETMedia-Standalone/wiki/Standalone‐Settings‐and‐Backups)**.
- **HandBrake** (optional, makes video smaller) is free.

### Does it work with Plex / Jellyfin / Kodi?

Yes. RipNETMedia names files the way media servers expect, so Plex, Jellyfin, Emby and
Kodi all pick them up. In setup (or **Settings → Media Server**) you can say which one
you use — but that only changes how a **second edition** of a movie is named; ordinary
names work everywhere.

### Does MP3 work, or only FLAC?

Both. Music CDs are always ripped to **FLAC** first (a perfect, lossless copy). If you
choose **MP3**, each track is then converted to MP3 (320 kbps by default), checked,
and the FLAC removed. Pick your preference in setup or on the **Quality Profiles**
page.

### Can I rip DVDs and Blu-rays, or only CDs?

All three. **Music CDs** work right out of the box. For **DVDs, Blu-rays and UHD
discs** you just need to install **MakeMKV** (free). A Blu-ray or UHD disc also needs
a drive that can read that format.

### Can other people on my network use the dashboard?

No. The dashboard runs at `http://127.0.0.1:47899/` and is only reachable on **your
own computer**. There is no login because nothing outside your PC can reach it.

### Where do my finished files go?

To the folders you chose under **Where your media goes** in setup (you can review them
on the **NAS Paths** page). You can use a folder on this PC or a shared folder on your
network (NAS).

### How do I back up my settings before reinstalling?

Open **Settings** and click **Export settings**. Keep that file safe (it contains your
API keys, so keep it private). After reinstalling, use **Import settings…** to restore
everything. See **[Your settings & backups](/Beldwain/RipNETMedia-Standalone/wiki/Standalone‐Settings‐and‐Backups)**.

### Why did Windows warn me when I installed it?

RipNETMedia isn't code-signed yet, so Windows shows a **"Windows protected your PC"**
message for new apps. It's expected — click **More info → Run anyway**. See
**[Installing](/Beldwain/RipNETMedia-Standalone/wiki/Standalone‐Installing)**.

### A disc I already ripped shows up again — what do I do?

That's **Duplicate Review**: RipNETMedia noticed the title is already on your NAS or in
your library and paused before copying. Open the job and pick **Copy Anyway**,
**Replace Existing**, **Save as Edition**, or **Cancel**. See
**[Ripping your first disc](/Beldwain/RipNETMedia-Standalone/wiki/Standalone‐Ripping‐Your‐First‐Disc)**.

### Something went wrong — how do I report it?

Go to **About → Download diagnostics** and attach the `.zip` to your report. It leaves
your API keys out, so it's safe to share. See
**[Fixing problems](/Beldwain/RipNETMedia-Standalone/wiki/Standalone‐Troubleshooting)**.
