# BoothMaster

Website: [boothmaster.app](https://boothmaster.app), with the plans and prices.

BoothMaster repairs and tidies your DJ library, edits cues and grids, builds playlists, mixes, and
prepares USB sticks. It keeps a library of its own. If you use Rekordbox, it moves your Rekordbox library
to BoothMaster in one step: your Rekordbox library is backed up first and left as it was, so if BoothMaster
isn't for you, you can go back to Rekordbox. It has not been tested with every DJ setup.

> **Before you use it, every time:** back up your BoothMaster library and keep a copy of your music
> files. Copy its library folder (*Settings > Your library* shows where it is) somewhere else.
>
> **Playing out:** carry a backup USB stick and check that it plays.
>
> You'll read and sign the [BoothMaster Licence Agreement](AGREEMENT.md) in the app before you use it.

## Plans

**Basic** is free. When your first licence is approved you also get **Top Dog** free for 30 days; after
that BoothMaster carries on with Basic, and nothing in your library is lost. **Tight Leash** and **Top Dog**
can be bought soon: [boothmaster.app](https://boothmaster.app#plans) has the prices.

## What you need

- A Mac with Apple silicon (M1 or newer), macOS 13 or later, or a PC with Windows 10 or 11. Intel Macs
  are not supported.
- To bring your Rekordbox library: Rekordbox 6 or 7, with the library on the same computer. To start
  fresh, you don't need Rekordbox.
- An internet connection when you first set it up. After that, BoothMaster checks its licence when it
  starts and every few hours; it keeps working offline for up to 14 days.

## 1. Download

Open the [latest release](https://github.com/wsachar/alphadog-beta/releases/latest). At the top, under
**Latest file downloads**:

- Mac: click **Download BoothMaster for Mac**. The file you get ends in `-arm64.dmg`.
- Windows: click **Download BoothMaster for Windows**. The file you get ends in `-Setup.exe`. If that link
  isn't there yet, the newest version is Mac only for now: the
  [releases page](https://github.com/wsachar/alphadog-beta/releases) has the newest Windows one.

You only need the one file for your computer. The *Mac update file* is for the app itself, and the
*Source code* files are not the app.

## 2. Install

### Mac

1. Open the downloaded `.dmg` and drag BoothMaster (the dog icon) into **Applications**.
2. Open it from Applications. macOS asks once whether you want to open an app downloaded from the
   Internet: click **Open**.

That is the only question: the app is signed with its developer's Apple Developer ID and notarized by
Apple. If macOS says instead that Apple "could not verify" the app, you have a very old download: download
the latest release again.

### Windows

Run the file you downloaded. If Windows shows "Windows protected your PC", click **More info**, then
**Run anyway**.

## 3. Sign the agreement and get your licence

BoothMaster needs a licence for your computer. It costs nothing to ask for one.

> **Confirm your e-mail address, or we never see your request.** After you send it, we e-mail you a link.
> Your request reaches us only once you open that link. The e-mail comes from **BoothMaster** with the
> subject *Confirm your e-mail for BoothMaster*. **It often lands in junk or spam**: if it isn't in your
> inbox within a few minutes, look there. The link works for 48 hours.

1. When BoothMaster opens, read the **Licence Agreement**, tick every point, type your full name and
   e-mail address, and click **Sign and create my licence request**.
2. Click **Send my request**. It contains your name, e-mail address, the signed agreement and an ID for
   your computer.
3. **Confirm your e-mail address.** Open the e-mail from BoothMaster and click the link in it. Not in your
   inbox? Check your **junk or spam** folder, and mark it *not junk* so your licence e-mail gets through
   too. Still nothing after a few minutes? Click **Send the e-mail again** in the app. Wrong address?
   Click **Wrong address? Sign again**.
4. **Wait for approval.** We check each request. Once yours is approved, your licence arrives in the app
   by itself and BoothMaster opens. You also get an e-mail with your licence key, from the same address
   (check junk or spam again).

You can close the app while you wait: it picks up where it left off when you open it again.

If the app can't reach the server, open **Can't send it? Copy the request and e-mail it** on the same
screen and send the request to the address shown. A licence key you get back by e-mail (it starts with
`ADB1-`) goes into **Already have a licence key?**.

## 4. First steps

1. Using Rekordbox? Back up your library in Rekordbox first (*File > Library > Backup Library*).
   BoothMaster reminds you each time it starts.
2. Setup goes one step at a time. First it asks how you want to start:
   - **I use Rekordbox**. Press **Move my Rekordbox library**, quit Rekordbox, then press **Move to
     BoothMaster**. BoothMaster backs up your Rekordbox library first, in a folder beside its own
     library, then moves your library (cues, playlists, tags, analysis and artwork) into one of its own,
     in a folder in your Music folder, and uses only that from then on. Your music files stay where they
     are. Your Rekordbox library is left as it was, and you can keep Rekordbox open. Rekordbox won't see
     the changes you make in BoothMaster, and BoothMaster can't copy them back. To go back to Rekordbox,
     open it: your library is there as you left it.

     If you used an earlier version in Rekordbox's own library, BoothMaster opens on this step and
     changes nothing until you move.

     Setup then works out your music folder (and your Dropbox folder, if your music is in Dropbox):
     press **Use this folder**.
   - **Start fresh**, for no Rekordbox library or a clean start. Press **Create my library**: BoothMaster
     makes its own library and a folder for your music, both in a folder in your Music folder, and
     Rekordbox never sees them. *Settings > Your library* shows where.
3. The last step shows where everything is saved: your library, your music and BoothMaster's automatic
   backups. If it says Time Machine isn't set up, turn it on, so a copy survives a lost or broken
   computer.

With Rekordbox, your music files are shared either way. After a move, if you use BoothMaster to move or
delete files (to merge duplicates or consolidate, for example), Rekordbox isn't told and will show those
tracks as missing.

**Help & Guide** in the sidebar has a guided tour and the manual. **Licence**, at the foot of the
sidebar, shows your version, your licence, when it ends and when it was last checked.

## Reporting a problem

Please report every bug, and any improvement you'd like: click **Issues** at the foot of the sidebar,
choose *Something's wrong* or *Idea or request*, and press **Send**. It goes straight to us with your
version and build filled in.

Please include what you did, what you expected, and what happened (a screenshot helps). For anything that
went wrong, the log folder helps too: *Settings > Diagnostics > Open logs folder*.

## Updating to a newer version

Versions go 2.0, 2.01, 2.02 and so on. BoothMaster offers a new version itself when one is out, on a Mac
and on Windows. You can also download it from the
[latest release](https://github.com/wsachar/alphadog-beta/releases/latest) and install it over the old
one. Your licence and settings carry over: you don't sign or ask again.

Coming from version 1.38 or earlier? The update installs over it like any other. On a Mac, the app in
Applications takes its new name, BoothMaster, the next time you quit it.

## When a licence ends

A licence ends on the date shown under **Licence**, or earlier if it is withdrawn or your copy is too old
to keep using (then install the latest version). BoothMaster then stops opening and says why; **Ask for a
new licence** on that screen sends a new request, and it costs nothing. **Your Rekordbox library and music
files are left exactly as they are** and keep working in Rekordbox. If you moved to BoothMaster, its own
library stays in your Music folder (*Settings > Your library* shows where).

## Removing it

Mac: drag BoothMaster (the dog icon) from Applications to the Bin. To remove its settings and licence too,
delete the folder `~/Library/Application Support/alphadog-beta` (in Finder: *Go > Go to Folder…*).
Windows: remove BoothMaster in *Settings > Apps*. Neither touches your Rekordbox library, or BoothMaster's
own library in your Music folder (before you remove the app, *Settings > Your library* shows where it is;
delete it yourself if you no longer want it).

---

BoothMaster is independent. It is not made, endorsed or supported by AlphaTheta, Pioneer DJ or Rekordbox.
Rekordbox is a trademark of AlphaTheta Corporation.
