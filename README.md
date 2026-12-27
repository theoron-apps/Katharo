<p align="center">
  <img src="assets/banner-en.webp" width="900" alt="Katharo — a disk cleaner for Mac">
</p>

<p align="center">
  <a href="https://theoron.app/api/download/katharo"><img src="https://img.shields.io/github/v/release/theoron-apps/Katharo?style=for-the-badge&label=Download&logo=apple&logoColor=white&labelColor=C2542D&color=26262C" alt="Download"></a>
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/theoron-apps/Katharo?style=flat-square&label=version&labelColor=26262C&color=3C3C44" alt="version"></a>
  <a href="../../releases"><img src="https://img.shields.io/github/downloads/theoron-apps/Katharo/total?style=flat-square&label=downloads&labelColor=26262C&color=3C3C44&logo=github&logoColor=white" alt="downloads"></a>
  <img src="https://img.shields.io/badge/macOS-15%2B-3C3C44?style=flat-square&labelColor=26262C&logo=apple&logoColor=white" alt="macOS 15+">
  <a href="https://t.me/TheoronApps"><img src="https://img.shields.io/badge/news-@TheoronApps-3C3C44?style=flat-square&labelColor=26262C&logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="https://theoron.app/en"><img src="https://img.shields.io/badge/website-theoron.app-3C3C44?style=flat-square&labelColor=26262C&logo=safari&logoColor=white" alt="theoron.app"></a>
</p>

<p align="center">
  by <a href="https://github.com/theoron-apps">Theoron</a> · English · <a href="README.uk.md">Українська</a>
</p>

**Katharo** is a free disk cleaner for Mac. It finds what is taking up space, shows what will change if you remove it, and waits for your decision. Its window is a sand garden: the size is drawn in the sand, and each kind of thing is a stone.

<p align="center">
  <img src="assets/demo-en.webp" width="900" alt="A cleanup from start to finish: stones for each kind of junk, the What Will Change list, and the freed space">
</p>

## Junk

- Old logs and crash reports.
- Downloads left over after app updates.
- Installers (.dmg) of apps that are already on your Mac, unfinished downloads and archives you have already unpacked — all in your Downloads folder.
- Old iPhone, iPad and iPod firmware.
- Leftovers of apps that are no longer on your Mac. Not on the first check: the app has to be gone for a week, and its files unchanged for two months.
- Data of apps you moved to the Trash yourself, a week later.
- Wallpapers and screen savers downloaded by macOS that you are not using now. It can download them again.

What Katharo is less sure about is never ticked for you.

## Before anything is removed

<p align="center">
  <img src="assets/warning-en.webp" width="900" alt="The What Will Change list shown before cleaning">
</p>

The first press does not remove anything. It opens **What Will Change**: each item, its size and what removing it means for you. Untick anything you want to keep. Only the second press removes.

- **Erased for good:** caches and leftover updates, which apps create or download again when needed, old logs and crash reports, wallpapers and screen savers downloaded by macOS, and chat files and temporary copies kept by Telegram. Telegram downloads chat files again if they are still in the chat.
- **To the Trash:** everything else. You can **Put Back** what you removed while it is still in the Trash. The space is freed when the Trash is emptied.
- **Erase Permanently** deletes only what Katharo itself put in the Trash, and asks first. The rest of your Trash stays.

## Files

<p align="center">
  <img src="assets/files-en.webp" width="900" alt="The Files tab: your files sorted by type as stones">
</p>

Your files sorted by type: videos, photos, audio, disk images, archives, documents, projects and more. Open a stone to see the largest ones. Katharo never ticks your files for you, and what you choose goes to the Trash.

## Recent

<p align="center">
  <img src="assets/recent-en.webp" width="900" alt="The Recent tab: a trail in the sand for each folder that grew">
</p>

What appeared or grew: since your last cleanup or over the last few days. The longer the trail in the sand, the more a folder gained. This tab only shows, it removes nothing. To compare, Katharo keeps a few size snapshots on this Mac, without file names.

## Duplicates

<p align="center">
  <img src="assets/duplicates-en.webp" width="900" alt="The Duplicates tab: a list of identical files, one copy stays">
</p>

Identical files in different places. Katharo looks for them only when you ask and compares the files themselves, not just their names. Nothing is ticked for you, one copy always stays, and what you choose goes to the Trash. Copies that something may depend on are shown with a lock and the reason.

## Disk map

<p align="center">
  <img src="assets/map-en.webp" width="900" alt="The disk map: folders as rings around the space in use">
</p>

Where the space went, as rings: folders around the used space, and their folders around them. Press one to step inside. The map needs Full Disk Access. It does not suggest removing folders: you can only move a single personal file to the Trash.

## Other disks and folders

<p align="center">
  <img src="assets/disks-en.webp" width="900" alt="The row of pebbles: this Mac, an external disk and a folder">
</p>

Next to this Mac there is room for external disks, USB sticks and any folder. Drag the pebbles into the order you like. Katharo reads a disk only after you choose it.

- On a disk it suggests two things: installers (.dmg) of apps you already have and archives (.zip) unpacked next to them. It may know an installer only by its file name, so check it. Nothing is ticked for you.
- What you choose goes to the Trash of that same disk. The space is freed when the Trash is emptied.
- It removes only from APFS and Mac OS Extended disks. ExFAT, FAT32, NTFS and network disks are only shown.
- Time Machine backups are not touched, and Katharo never erases or formats disks.

## Apps

<p align="center">
  <img src="assets/programs-en.webp" width="900" alt="The Apps tab: caches and downloads, a stone for every app">
</p>

What each app has piled up, a stone for every app:

- App and browser caches. Passwords and sign-ins stay.
- Telegram for macOS: photos, videos and files it keeps from your chats, its temporary copies, copies of files you sent, and files you saved to Downloads. You choose how old: everything, or older than a week, a month, three months or a year. Messages and secret chats are not touched. Copies of files you sent go to the Trash and are never ticked for you.

### Uninstaller

<p align="center">
  <img src="assets/uninstaller-en.webp" width="900" alt="The Uninstaller: an app, its caches and its data, each with its own checkbox">
</p>

The small stone with a bin at the top right. If you have not opened an app for more than a month, it says since when, but only if macOS has a record of it. Remove an app together with the data it keeps elsewhere on your Mac. You choose what goes with it: the data may hold sign-ins, history and your files. Some settings and data may stay, and a paid subscription is not cancelled by removing the app. A few apps installed with a password have to be removed in Finder.

## Developer

<p align="center">
  <img src="assets/developer-en.webp" width="900" alt="The Developer tab: old iOS files, build folders and caches as stones">
</p>

A separate tab for people who write code: old iOS device support files and build folders of Xcode, package caches (Homebrew, npm, pip and others), editor caches, test browsers and the cache of the Python that comes with Xcode. Also old build folders of projects from Xcode, Swift, npm and Rust: they are never ticked for you and go only to the Trash. Each comes with a note on what it takes to get it back and what may not come back. Old Homebrew versions are only shown, with the command that removes them.

## Assistant (optional)

<p align="center">
  <img src="assets/assistant-en.webp" width="900" alt="The assistant: a question, an answer and rows with sizes">
</p>

You can add your own key from an AI service and ask questions in plain words. The assistant reads folders and gives advice.

- **Only you delete.** It cannot delete, move or tick anything itself. Ask it to remove something, and Katharo shows what it found: the name, the place and the size. Only your click moves it to the Trash. If an app is still using it, another button asks that app to quit.
- **Ask about any file.** Drop a file or a folder on the conversation or on the menu bar icon. File contents stay closed unless you allow them.
- **Answers you can press.** A folder or a tab named in the answer opens with a click, a row with an arrow opens to show what is inside, and when the assistant asks you something, you can pick a ready answer.
- **What is sent.** Your questions, the names, sizes and dates of folders and files, and also disk space, the macOS version, the date and the app language go to the service your key is from. This can include whether a file or an app is in use now, and an app’s version. File contents are sent only if you allow it.
- **What stays closed.** The keychain, Mail and Messages, always. The contents of files that look like they hold passwords or keys are not sent, but not every such file can be recognised.
- **What it costs.** The service may charge you for your key under its own terms. You can set a monthly limit; it applies to each key separately. Katharo counts by the service’s public prices, so the bill may differ a little; if it does not know a price, it shows tokens instead.
- **Take the answer with you.** Select words with the mouse and copy them, or copy the whole answer.
- **Questions made for your Mac.** Off by default. If you turn it on, once a day a simple model suggests a few questions. The arrow next to them asks for other ones at once. For that Katharo sends totals by kind of file, disk space, the macOS version, the date, the app language and its earlier questions, but no names of files or folders.

## Light that follows your day

<p align="center">
  <img src="assets/day.webp" width="900" alt="Morning, day, evening and night light on the same stones">
</p>

Morning, day, evening and night, by your Mac’s clock and time zone. The shadows move with the sun, and at night the sand turns dark.

## Also

- **Menu bar icon.** Off by default. One strip shows apps, files, junk and free space, and below it is what grew in a day. Apps and files appear once you have opened **Recent** or **Disk map**. Ask the assistant and read the answer right there. The icon turns orange when space is low and fills up during a cleanup. Drop an app on it to open the Uninstaller. Nothing is removed from the icon itself.
- **Reminders.** Off by default: turn on the menu bar icon in Settings, then Reminders below it. When space is low or junk piles up, once a week at most.
- **Leave Alone.** Tell Katharo not to touch something, and it stops suggesting it.
- **Freed in all.** After a cleanup and in Settings you see how much has been erased since the first one. What is still in the Trash does not count.
- **NotchIsland.** If you use [NotchIsland](https://github.com/theoron-apps/NotchIsland) 7.6 or later, it shows a cleanup in a drop under the island. Katharo sends it only numbers, no names. You can turn this off in Settings.
- **Three languages:** English, Russian and Ukrainian.
- **Updates in one press:** Katharo tells you when a new version is out, installs it and opens again.

## Careful by design

- Saved passwords and the keychain, browser cookies, Mail and Messages data, the Photos library and iCloud files are off limits.
- What an open app is using is skipped. Katharo asks an app to quit only when you press **Quit It** in the assistant’s answer. Most apps then ask about unsaved work, but some may not. **Force Quit** is a separate press with a warning, and it is never offered for Apple’s apps or virtual machines.
- Fresh logs, updates and downloads are left alone for a while.
- Each item is checked again right before it is removed. If it is in use, or your file has changed, it stays.
- Katharo never asks for an administrator password.

## Requirements

- macOS 15 Sequoia or later
- A Mac with Apple silicon or Intel

## Install

1. Download [`Katharo-v<version>-<build>.dmg`](https://theoron.app/api/download/katharo).
2. Open the file and drag **Katharo** into **Applications**.

### Opening it the first time

Katharo is signed with Theoron’s own certificate and is **not notarized by Apple**: Apple has not checked it. So macOS stops it the first time. Download it only from this page.

1. Open Katharo from Applications. When macOS shows a warning, click **Done**. Do not move the app to the Trash.
2. Open **System Settings → Privacy & Security** and scroll down to **Security**.
3. Next to the message about Katharo, click **Open Anyway**. The button is there for about an hour after step 1.
4. If a warning appears again, confirm that you want to open the app (**Open Anyway** or **Open**), then enter your password or use Touch ID.

From then on it opens like any other app.

To check that the download is intact, run `shasum -a 256 ~/Downloads/Katharo-*.dmg` in Terminal and compare the result with the SHA-256 line in the release notes.

## Full Disk Access

To see all the junk, Katharo needs access to the disk. On first launch press **Give Access**. System Settings open under **Privacy & Security → Full Disk Access**, and Katharo puts a small pad with its icon next to the list: drag the icon into the list. If Katharo is already there, just turn it on. macOS will ask to open Katharo again.

On macOS 27.3 or later the list no longer accepts dragging, so the pad shows the steps instead: open **Full Disk Access**, press **+**, pick Katharo in Applications and choose full access, not single folders.

You can also continue without it: Katharo will see less and will tell you so.

## Update

When a new version is out, press **Update**. Katharo downloads it, checks its checksum and signature, replaces itself and opens again. Nothing is installed without your press. If you added a key for the assistant, macOS asks for your Mac password when you first open the assistant after an update, so that the new version can read the key: press **Always Allow**. Katharo does not see the password. If Katharo cannot replace itself, it puts the new DMG in Downloads, and you drag the app to Applications as the first time.

## Privacy

- No account, no ads, no usage statistics.
- Searching and cleaning happen on your Mac.
- Katharo goes online to check GitHub for a new version and, if you press **Update**, to get it.
- The assistant is off until you add your own key. When you ask it something, your question and details about folders and files go to the service your key is from. Without your press it sends a request only if you turn on daily questions.
- Your key is kept in the Keychain of this Mac.

## Uninstall

First put back anything you still want from what Katharo moved to the Trash, and anything it says is set aside in its folder. If you added keys for the assistant, choose each of those services in Katharo’s settings and press **Remove Key**. Then quit Katharo and move it from Applications to the Trash. Its records are in `~/Library/Application Support/Katharo` and its settings in `~/Library/Preferences/com.theoron.katharo.plist`; you can delete both.

## License

Katharo is free to download and use. Its source code is not public. © 2026 Theoron.

## Contact

<img src="assets/icon.png" width="64" align="left" alt="Katharo icon">

News and support: Telegram [@TheoronApps](https://t.me/TheoronApps).<br>
Something broke or looks odd? [Tell us in Issues](../../issues/new).
