# Favorites (`DATABASE.Favorites`)

> **Type**: `web` Softapp Launcher Manifest Entry  
> **Target App Route**: `APK:Softapps/Scanalyzer.Like.audio/Web_Front/dist/index.html?solo=1#/favorites`

---

## 📌 Architectural Purpose & Role

This directory serves as a **Softapp Launcher & Manifest Declaration** for the APK.audio WebPortal launcher.

### Why this directory contains no standalone executable source code:
- **UI & Frontend Implementation**: Built directly within the consolidated Single-Page Application (SPA) frontend in [`Scanalyzer.Like.audio`](../Scanalyzer.Like.audio/Web_Front) and loaded via deep-link routes (e.g. `APK:Softapps/Scanalyzer.Like.audio/Web_Front/dist/index.html?solo=1#/favorites`).
- **Backend / DSP Engine**: Feature extraction and data processing are handled by high-performance Rust WASM engines in `oaRustCore` or centralized Python MQTT storage services.
- **Manifest Definition**: This folder registers `Favorites` on the WebPortal launch grid via `display.json`.

---

## ⚙️ Manifest Metadata

- **Description**: EXECUTION: DEVICE UNDER TEST — Starred sample inspector and crate-digging favorite manager. Star lists are saved directly to local sidecars.
- **Arrays In**: `['starred_sample_list']`
- **Data Out**: `['favorites_manifest']`
- **Data Channels**: `['APK.audio/Gui/Display/Scanalyzer_Favorites', 'apkos/scanalyzer/handoff']`
