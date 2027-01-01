<div align="center">

<img src="images/icon.svg" width="96" alt="Verso icon">

# Verso

**The all-in-one automated tool for film post-processing**

From scan to finished photo in a single app

## [verso.eljagi.com](https://verso.eljagi.com/en/)

English · [简体中文](README.zh-CN.md)

[**Download**](https://github.com/ELjagi623/Verso/releases/latest) · [User Guide (PDF)](https://verso.eljagi.com/manual/Verso-Manual-en.pdf)

</div>

[![A roll of 18 photos in Verso, framed and converted](images/roll.webp)](https://verso.eljagi.com/en/)

Verso turns a roll of scanned negatives into finished photos. Import, framing, conversion, dust removal and export all run in one workflow. Verso is in public beta and every feature is free to use.

> [!NOTE]
> Verso is closed source. This repository provides the installers only.

## Download

Installers are available on the official website, [**verso.eljagi.com**](https://verso.eljagi.com/en/), and on the [Releases](https://github.com/ELjagi623/Verso/releases/latest) page.

| System | Requirements | Installer |
|---|---|---|
| Windows | Windows 10 or 11, 64-bit, Intel or AMD | [`.exe`](https://github.com/ELjagi623/Verso/releases/latest) |
| macOS | macOS 13.4 or later, Apple silicon | [`.dmg`](https://github.com/ELjagi623/Verso/releases/latest) |

The first launch needs an internet connection to download the models, about 37 MB. After that, Verso works offline for up to 3 days at a time. No activation code is needed during the beta.

If macOS cannot verify the developer, go to **System Settings → Privacy & Security** and click **Open Anyway**. The [User Guide](https://verso.eljagi.com/manual/Verso-Manual-en.pdf) covers installation on both systems step by step.

## Features

### A node editor for the whole roll

Every step is a node on the canvas. Connect the photo source, the processing steps and the export folders once. Each roll after that is processed and filed automatically.

- Add, remove or reorder steps
- Let each step run on its own or wait for confirmation
- Slide film skips conversion automatically
- Project folders are created and named by rule

![The workflow editor, with folders on the left and processing steps on the right](images/workflow.webp)

### Automatic import

Verso watches the scanner output folder and checks camera cards as they are connected. New photos appear as a notification. Confirm the name and film, and the roll is processed. Files are copied and verified, and the originals are never altered.

### Conversion in density space

Verso does not simply invert the image. It follows the path of a darkroom print: density is measured frame by frame, the orange mask is removed layer by layer, and the positive is printed along a paper curve.

| Negative | Positive |
|:---:|:---:|
| ![Orange color negative of a bridge over a river](images/negative.webp) | ![The same frame as a positive](images/positive.webp) |

<sub>Fujifilm Industrial 100, with brightness and color adjusted in Verso</sub>

### Automatic framing

A long scan is split into single frames. Each one is aligned on all four edges and straightened. Frames with low confidence are flagged for review.

![A strip of six negatives above the six separated frames](images/frames.webp)

### Dust removal without infrared

Dust, hair and scratches are recognized in the image itself. Every repair can be reviewed or undone, and a brush covers anything missed.

| Before | After |
|:---:|:---:|
| ![A hair and white specks in a blue sky](images/dust-before.webp) | ![The same sky after dust removal](images/dust-after.webp) |

### Simple and Pro modes

Simple mode has seven sliders. Pro mode adds print controls, curves, an eight-color mixer and `.cube` LUTs. Switch at any time without losing adjustments, and apply the result to the entire roll.

<p align="center">
  <img src="images/simple.webp" width="240" alt="Simple mode with seven sliders">
  &nbsp;&nbsp;&nbsp;
  <img src="images/pro.webp" width="240" alt="Pro mode with histogram, print controls and tone">
</p>

### Several formats in one export

Export JPG for sharing and TIFF for archiving in a single pass, each to its own folder. Contact sheets, share images and film borders are included.

![The export panel with JPG and TIFF outputs](images/export.webp)

## In-house models

| Model | Task | Internal test result |
|---|---|---|
| **Verso Bezel** 1.0 | Framing | 41 of 41 frames within 0.3 mm on every edge |
| **Verso Sable** 0.6.0 | Dust removal | 66.3% of dust detected, up from 34.5% with the previous model |
| **Verso Umber** | Color correction | Preview |

Bezel and Sable are pretrained with JEPA (Joint-Embedding Predictive Architecture). Test methods and limits are described on the [website](https://verso.eljagi.com/en/#models).

> [!IMPORTANT]
> Bezel currently supports full-frame 135 only. Formats such as 120 and half frame use rule-based framing, so reviewing each crop is recommended.

## Specifications

| | |
|---|---|
| Film types | Color negative, black-and-white negative, slide film |
| Import | TIFF, JPG, PNG, BMP, JPEG XL, PSD / PSB, HEIC, DNG and RAW from major cameras |
| Export | TIFF, JPG, PNG, JPEG XL (lossless) |
| Color spaces | sRGB, Display P3, Adobe RGB, ProPhoto RGB |
| Memory | 8 GB minimum, 16 GB recommended |
| Graphics | No dedicated graphics card needed |
| Interface | English and Simplified Chinese, light and dark |

## Privacy

Framing, conversion, dust removal and export all run on the local computer. Photos are not uploaded during processing.

## Updates and feedback

On Windows, new versions download in the background and install from within the app. On macOS, download the new version here and replace Verso in Applications.

To report a problem or suggest a feature, click **Feedback** at the top right of the app or [open an issue](https://github.com/ELjagi623/Verso/issues).
