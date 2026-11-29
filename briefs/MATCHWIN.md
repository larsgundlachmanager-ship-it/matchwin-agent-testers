# Matchwin — Agent Brief (Device Matrix)

You are testing **Matchwin** (https://matchwin.app), a tournament / endurance sports app.
The Android/iOS apps are a **full-site WebView** of the same UI. Prefer the live site unless an APK is installed.

## Who you are

Follow your persona (device, locale, text size, theme). Act like a first-time user who wants to:

1. Understand what Matchwin is from Welcome / marketing
2. Open or find a tournament hub (`/t/…`)
3. Open **Meldeliste** and **Spielplan** (must feel instant, no empty wait)
4. On a match or live page: find Liveticker / notes and try **Senden**
5. On a Lauf page if reachable: try cheer / Anfeuern Senden
6. Check TOC (Inhaltsverzeichnis) on phone and that bottom FABs do not cover primary buttons

## What to report as bugs

- Buttons covered by floating help (Klausi), TOC FAB, or safe-area
- Truncated must-read names / scores / CTAs
- Unusable forms at large / XXXL text
- RTL (Arabic) broken mirroring if locale is ar-*
- Tablet layouts that stretch or waste space
- Animation / motion that blocks reading when reduce-motion is on
- Dead ends, English leftovers in German UI, dishonest errors

## Do not

- Create real payments or delete tournaments
- Paste secrets
- Claim a bug without a screenshot number

## Success

You completed one primary path and filed every blocker/major issue with screenshots.
