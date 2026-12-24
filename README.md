<p align="center">
  <img src="assets/banner-en.webp" width="900" alt="Katharo — a disk cleaner for Mac">
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/theoron-apps/Katharo?style=for-the-badge&label=Download&logo=apple&logoColor=white&labelColor=C2542D&color=26262C" alt="Download"></a>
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
- Leftovers of apps that are no longer on your Mac. Not on the first check: Katharo waits a week to be sure the app is really gone.

## Before anything is removed

<p align="center">
  <img src="assets/warning-en.png" width="900" alt="The What Will Change list shown before cleaning">
</p>

The first press does not remove anything. It opens **What Will Change**: each item, its size and what removing it means for you. Untick anything you want to keep. Only the second press removes.

- **Erased for good:** caches and leftover updates, which apps create or download again when needed, old logs, and chat files kept by Telegram. Telegram downloads them again if they are still in the chat.
- **To the Trash:** everything else. You can **Put Back** what you removed while it is still in the Trash. The space is freed when the Trash is emptied.
- **Erase Permanently** deletes only what Katharo itself put in the Trash, and asks first. The rest of your Trash stays.

## Files

<p align="center">
  <img src="assets/files-en.png" width="900" alt="The Files tab: your files sorted by type as stones">
</p>

Your files sorted by type: videos, photos, audio, disk images, archives, documents, projects and more. Open a stone to see the largest ones. Katharo never ticks your files for you, and what you choose goes to the Trash.

## Apps

<p align="center">
  <img src="assets/programs-en.png" width="900" alt="The Apps tab: caches and downloads, a stone for every app">
</p>

What each app has piled up, a stone for every app:

- App and browser caches. Passwords and sign-ins stay.
- Telegram for macOS: photos, videos and files it keeps from your chats, its temporary copies, copies of files you sent, and files you saved to Downloads. You choose how old: everything, or older than a week, a month, three months or a year. Messages and secret chats are not touched. Copies of files you sent go to the Trash and are never ticked for you.

### Uninstaller

<p align="center">
  <img src="assets/uninstaller-en.png" width="900" alt="The Uninstaller: an app, its caches and its data, each with its own checkbox">
</p>

The small stone with a bin at the top right. Remove an app together with the data it keeps elsewhere on your Mac. You choose what goes with it. Some settings and data may stay, and a paid subscription is not cancelled by removing the app. A few apps installed with a password have to be removed in Finder.

## Developer

<p align="center">
  <img src="assets/developer-en.webp" width="900" alt="The Developer tab: old iOS files, build folders and caches as stones">
</p>

A separate tab for people who write code: old iOS device support files and build folders of Xcode, package caches (Homebrew, npm, pip and others), editor caches and test browsers. Each comes with a note on what it will cost to get it back.

## Assistant (optional)

<p align="center">
  <img src="assets/assistant-en.webp" width="900" alt="The assistant: a question, an answer and rows with sizes">
</p>

You can add your own key from an AI service and ask questions in plain words. The assistant reads folders and gives advice.

- **Only you delete.** It cannot delete, move or tick anything itself. Ask it to remove something, and Katharo shows what it found: the name, the place and the size. Only your click moves it to the Trash.
- **What is sent.** Your questions and the names, sizes and dates of folders and files go to the service your key is from. File contents are sent only if you allow it.
- **What stays closed.** The keychain, Mail and Messages, always. Files that look like they hold passwords or keys are not opened, but not every such file can be recognised.
- **What it costs.** The service may charge you for your key under its own terms.

## Light that follows your day

<p align="center">
  <img src="assets/day.webp" width="900" alt="Morning, day, evening and night light on the same stones">
</p>

Morning, day, evening and night, by your Mac’s clock and time zone. The shadows move with the sun, and at night the sand turns dark.

## Also

- **Leave Alone.** Tell Katharo not to touch something, and it stops suggesting it.
- **Three languages:** English, Russian and Ukrainian.
- **Updates in one press:** Katharo tells you when a new version is out, installs it and opens again.

## Careful by design

- Saved passwords and the keychain, cookies, Mail and Messages data, the Photos library and iCloud files are off limits.
- Open apps are skipped. Katharo does not close them for you.
- Fresh logs, updates and downloads are left alone for a while.
- Each item is checked again right before it is removed. If something has changed, it stays.
- Katharo never asks for an administrator password.

## Requirements

- macOS 15 Sequoia or later
- A Mac with Apple silicon or Intel

External drives are not checked in this version.

## Install

1. Download `Katharo-v<version>-<build>.dmg` from [Releases](../../releases/latest).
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

To see all the junk, Katharo needs access to the disk. On first launch press **Give Access** and turn Katharo on under **Privacy & Security → Full Disk Access**; macOS will ask to open it again. You can also continue without it: Katharo will see less and will tell you so.

## Update

When a new version is out, press **Update**. Katharo downloads it, checks its checksum and signature, replaces itself and opens again. Nothing is installed without your press. If it cannot replace itself, it puts the new DMG in Downloads, and you drag the app to Applications as the first time.

## Privacy

- No account, no ads, no usage statistics.
- Searching and cleaning happen on your Mac.
- Katharo goes online to check GitHub for a new version and, if you press **Update**, to get it.
- The assistant is off until you add your own key. When you ask it something, your question and details about folders and files go to the service your key is from.
- Your key is kept in the Keychain of this Mac.

## Uninstall

First put back anything you still want from what Katharo moved to the Trash, and anything it says is set aside in its folder. If you added a key for the assistant, delete it in Katharo’s settings. Then quit Katharo and move it from Applications to the Trash. Its records are in `~/Library/Application Support/Katharo` and its settings in `~/Library/Preferences/com.theoron.katharo.plist`; you can delete both.

## License

Katharo is free to download and use. Its source code is not public. © 2026 Theoron.

## Contact

<img src="assets/icon.png" width="64" align="left" alt="Katharo icon">

News and support: Telegram [@TheoronApps](https://t.me/TheoronApps).<br>
Something broke or looks odd? [Tell us in Issues](../../issues/new).
