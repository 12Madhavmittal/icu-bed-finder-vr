# ICU Bed Finder VR

**Team Infinite Loop · Young Innovators STEM Lab (YISL)**

> We don't just tell you where the hospital is. We tell you where help is waiting.

In a medical emergency, families often rush from one hospital to another, only to hear "No ICU bed available." ICU Bed Finder shows live ICU bed availability at nearby hospitals, guides you to the nearest free bed, and alerts the hospital before you arrive.

**Live demo:** https://12madhavmittal.github.io/icu-bed-finder-vr/

This repository contains a **3D / VR prototype** of the app. It runs in the browser on a **Meta Quest** headset, a desktop computer or a phone.

## How it works (3 steps)

1. **Choose your area**: on the panel or by pointing at a pin on the 3D map. Each area shows how many nearby hospitals have a free ICU bed.
2. **Pick a hospital**: hospitals with free ICU beds are shown in green, both in the list and as 3D buildings with green light beams. Full hospitals are red.
3. **Confirm**: the hospital is alerted that a patient is on the way, and an ambulance drives along the route on the 3D map.

## Features

- Works in **VR (Meta Quest)**, on **desktop** and on **mobile**
- **3D design**: raised buttons that push in when pressed, and a live 3D city map with hospital buildings, bed-status light beams and an animated ambulance route
- **Easy VR input**: works with **hand tracking** (pinch), **controllers** (trigger) or **just looking** at a button for 2 seconds
- The menu appears straight in front of you when you enter VR
- **Two languages**: English and हिन्दी (Hindi), switchable at any time
- Single `index.html` file with no build step

## Controls

| Device | How to select |
|---|---|
| Meta Quest, hands | Point your hand at a button and **pinch** (thumb + index finger) |
| Meta Quest, controllers | Aim the ray at a button and pull the **trigger** |
| Any VR headset, no hands or controllers | **Look** at a button for 2 seconds |
| Desktop | **Click** with the mouse. Drag to look around |
| Phone | **Tap** a button (landscape works best) |

## Run it

**Online:** see GitHub Pages below.

**On your computer:** open `index.html` in Chrome or Edge, or run a local server:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

An internet connection is needed because A-Frame and the fonts load from a CDN.

## Publish with GitHub Pages

1. Push this folder to a GitHub repository.
2. On GitHub, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then select **main** and **/ (root)**, and click **Save**.
4. After a minute or two, the site is live at `https://<your-username>.github.io/<repo-name>/`

## Open it in VR (Meta Quest)

1. Put on the headset and open the **Meta Quest Browser**.
2. Go to your GitHub Pages link.
3. Tap the **VR goggles** button in the bottom-right corner to enter VR.
4. If the browser asks to allow hand tracking, choose **Allow**.

VR mode only works from an `https://` link (like GitHub Pages). Opening `index.html` as a file on the headset will not enter VR.

## Built with

- [A-Frame](https://aframe.io) 1.7.1 (WebXR)
- Noto Sans and Noto Sans Devanagari (Google Fonts)

## Note

All hospital names and bed numbers are **fictional demo data** for the presentation. A real version would get live bed data from hospitals through a hospital dashboard. **In a real emergency, call 112.**
