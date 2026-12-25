<div align="center">

# Cursor Buddy

**A cute character that follows your mouse around. Free for Mac, in beta for Windows.**

English ・ [繁體中文](README.zh-TW.md)

[**Download for Mac**](https://jesuschris.pages.dev/en/cursor-buddy/) ・ [**Download for Windows (beta)**](https://github.com/chrisj890926/cursor-buddy/releases) ・ [Try it in your browser](https://jesuschris.pages.dev/en/cursor-buddy/)

<img src="docs/images/mochi-illustration.gif" width="480" alt="Animated illustration: Mochi the cat follows the pointer. A click makes hearts, a right-click makes a blue ring and stars, and dragging leaves a sparkle trail. Then Mochi becomes the pointer itself.">

<sub>Animated illustration. Mochi and the effects are drawn larger than in the app.</sub>

<img src="docs/images/demo.gif" width="800" alt="Mochi the cat follows the pointer: a click makes hearts, a right-click makes a ring and stars, and dragging leaves a sparkle trail">

<sub>Recorded in the try-it area on the website.</sub>

</div>

## What it does

- **Follows your pointer.** The character trots along beside it, or becomes the pointer itself.
- **Reacts to your mouse.** Click for hearts, right-click for stars, drag for a sparkle trail.
- **21 original characters.** Each comes in a companion style and a pointer style.
- **Takes your own pictures.** Add a transparent PNG and it appears in the menu.
- **Fits your screen.** Scale from 50% to 200%.
- **Speaks English and Traditional Chinese.** It follows your system language, or you can choose.
- **Keeps to itself.** It doesn't read your files or collect data. Its only network request checks for a new version.

<img src="docs/images/characters.png" width="800" alt="The 21 built-in characters, plus Mochi, Clicky Crab and Pebble Elephant in pointer style">

<details>
<summary>See the Characters menu</summary>

<img src="docs/images/menus-en.png" width="800" alt="The Characters menu on a Mac, next to the submenu with the pointer versions">

Shown on a Mac. On Windows, the pointer versions are also at the top of **Characters**.

</details>

## Install on a Mac

You need macOS 14 or later, on Apple silicon or Intel.

The app has only an ad-hoc signature and **isn't notarized by Apple**, so macOS blocks it the first time. You only need to do this once:

1. Download the `.dmg` from the [website](https://jesuschris.pages.dev/en/cursor-buddy/) or [Releases](https://github.com/chrisj890926/cursor-buddy/releases), open it, and drag Cursor Buddy to **Applications**.
2. Double-click Cursor Buddy in Applications. When macOS says it was not opened, click **Done**.
3. Open **System Settings → Privacy & Security**, scroll down to **Security**, and click **Open Anyway**.
4. Click **Open Anyway** again, then enter your Mac password or use Touch ID.

The character icon appears in the menu bar. [Guide with pictures](https://jesuschris.pages.dev/en/cursor-buddy/#install)

## Install on Windows (beta)

You need Windows 10 or 11.

1. Download a zip from [Releases](https://github.com/chrisj890926/cursor-buddy/releases). Most PCs need **x64**. Snapdragon and other ARM laptops need **arm64**.
2. Right-click the zip, choose **Extract All…**, then double-click `CursorBuddy.exe`.
3. If you see "Windows protected your PC", click **More info**, then **Run anyway**. This appears because the app has no paid code-signing certificate.

The character icon appears next to the clock. If you can't see it, click **^**. [Guide with pictures](https://jesuschris.pages.dev/en/cursor-buddy/windows/#install)

## Update

The app checks for a new version when it starts and tells you if there is one. Quit Cursor Buddy first, then:

- **Mac:** download the new `.dmg` and drag the app to Applications again.
- **Windows:** download the new zip and replace the old `CursorBuddy.exe`.

**Your own pictures are kept.** So are your settings, any built-in characters you changed, and the ones you removed. They live in a separate folder that updates don't overwrite:

- Mac: `~/Library/Application Support/CursorBuddy`
- Windows: `%APPDATA%\CursorBuddy`

This was tested by upgrading from 1.0.5 to 1.0.6 on both systems and comparing every file.

## Known limits

- **Windows is a beta.** The x64 version passed automated tests on a cloud Windows PC, but hasn't been tried on a physical PC. The arm64 version has been built but never run.
- **Dual monitors and launch at startup** haven't been widely tested on Windows.
- **On Windows, pointer-style characters appear together with the normal arrow.** To see only the character, untick **Show system pointer** in the menu.
- **Neither version has a paid developer signature,** which is why both systems warn you the first time.

Found a problem? Tell me on [Instagram](https://www.instagram.com/jesuschris.studio/).

## Check your download

Each release includes `SHA256SUMS.txt`. Run one of these and compare the result:

```
# Mac
shasum -a 256 CursorBuddy-1.0.6.dmg

# Windows
certutil -hashfile CursorBuddy-Windows-x64-1.0.6.zip SHA256
```

## About this project

Cursor Buddy is a personal project by Jesus Chris, built with the help of several AI coding agents. The Mac app is written in Swift, and the Windows app in C# on .NET 8.

This repository holds the downloads and this guide. The source code isn't public.

[Website](https://jesuschris.pages.dev/en/cursor-buddy/) ・ [What's new](https://jesuschris.pages.dev/en/updates/) ・ [Use your own art](https://jesuschris.pages.dev/en/cursor-buddy/custom/) ・ [Privacy](https://jesuschris.pages.dev/en/privacy)
