# QR Offline

A QR code generator in one HTML file. It works with no internet connection: the QR encoder is bundled inside the file, so nothing is loaded from a CDN or fetched at runtime.

## What it does

Type or paste a link, and the QR code is drawn as you type. Pick a colour, a shape for the modules and a size, then download the result as a PNG, either on a white background or on a transparent one.

## Features

- Link or plain text input, with a clear button
- Seven preset colours plus a custom colour picker with a hex field
- Preview on a white or transparent background (transparent shows the checkerboard)
- Three module shapes: sharp, rounded, dots
- Export size: 512, 1024 or 2048 px
- Download as PNG with a white background or with no background
- Keeps the last colour, shape, size and background you used
- No network use at all: no CDN, no web fonts, no external scripts

## Run it

Open `index.html` in any browser. On a phone, copy the file to the phone and open it from a file manager, or put it on any web host and open that page.

## Screenshots

| | |
|---|---|
| ![Empty state](screenshots/empty-state.png) | ![QR code for a GitHub link](screenshots/qr-github-link.png) |
| Empty state | A QR code for https://github.com/Amgad-sabry1 |

![QR code on a transparent background](screenshots/red-qr-transparent.png)

<img src="screenshots/app-icon.png" alt="App icon" width="180">

Develop by  Amgad Sabry
