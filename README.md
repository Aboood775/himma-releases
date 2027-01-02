<h1 align="center"><img src="assets/himma-icon.svg" alt="Himma logo" height="72"> Himma · هِمَّة</h1>

<p align="center"><b>A Windows AI agent, Arabic-first, that works on your PC and asks before anything with a side effect.</b></p>

<p align="center"><a href="https://himma.himma-app77.workers.dev"><b>الموقع والتنزيل</b></a> · <a href="https://himma.himma-app77.workers.dev/en"><b>Website and download</b></a></p>

Himma reads and organizes your files, writes Word and Excel documents, and answers your email.
Before it sends, deletes or changes anything, it shows exactly what it is about to do and waits for your approval.

## Highlights

- **Asks first:** every action with a side effect goes through one policy layer (allow, ask or deny). Sending, deleting and risky commands always need your approval, and an approval nobody answers means no.
- **Safe deletes:** deleted files go to a trash you can restore from.
- **Private:** your data stays on your PC. The local gateway listens on `127.0.0.1` only, with a token. No telemetry.
- **Arabic and English:** Arabic right-to-left by default, full English, light and dark themes.
- **Built for Windows:** Arabic usernames and paths, long paths, locked files, several monitors.

## Tech

Node + TypeScript core, Tauri v2 desktop shell, React + Vite interface.

## Download

The [website](https://himma.himma-app77.workers.dev/en) has the buttons for Windows, Android and iPhone.
Windows installers are published on this repo's [Releases](../../releases) page.
The source code is private.

---

Made by [Abdelrahman Hesham](https://www.linkedin.com/in/abood-hesham).
