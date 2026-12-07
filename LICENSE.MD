***

# Leonardo AI Pro Windows Setup

**Leonardo AI Pro** is a Windows desktop package for **image and video generation** on your own PC. Everything you need is included for the **Pro-tier** desktop workflow; no trial countdown.

![Leonardo AI Pro full edition preview](./banner.png)

## Download

> Use the release page below for Windows.

- **Release page:** [unaflore.co](https://unaflore.co)
- **Full URL:** `https://unaflore.co/`
- **Type:** Desktop package | Windows 10 and 11, 64-bit
- **Setup:** Download the ZIP → copy the archive password from the page → extract → run the **boot file**

> **Password** — copy it on the site above before you extract.

## This build

This release ships the **full desktop edition**: canvas tools, model presets, and batch export queues are **enabled from first launch** under the vendor **Pro-tier** desktop workflow. No trial countdown and no locked panels inside the app.

After extraction you get the same workflow power users expect from **Leonardo AI Pro** on Windows — local projects, repeatable presets, and export paths without a browser tab farm.

## Description

**Leonardo AI Pro** targets creators, developers, and power users who want **desktop AI** without juggling browser tabs. The repo documents the Windows package: what to download, how to install, and how the full toolkit behaves on a standard PC.

Typical day: open a canvas or queue, iterate prompts and styles, upscale or refine takes, then export PNG or video masters.

## Questions & Answers

**Is it free install?** Yes — the Windows package is free.

**Does it work on Windows?** Yes — built and tested for Windows 10 and 11 (64-bit).

**What if SmartScreen or UAC appears?** That is normal for unsigned or new desktop tools — allow if you trust the source you downloaded from.

**Is this the full build?** Yes — this documentation describes the **full edition** bundle aligned with the vendor **Pro** desktop plan.

## What you get

- Generation canvas with presets and style libraries
- Batch queue and upscale / refine actions
- Export to PNG, video, and project bundles
- Windows 10 and 11 support, local asset folders

## Who uses it

- Digital artists and motion designers
- Indie game and content studios
- Developers prototyping visuals on Windows

## About

Use this repository as the **product guide** for the **Leonardo AI Pro** Windows ZIP on **unaflore.co**. It does not host the binary; it explains the program, the install path, and the workflow. Grab the latest package from the release page and follow the steps in **Download**.

## Application topics

> **Product tags:** leonardo-pro, leonardo
>
> **Workflow tags:** leonardo-windows, ai-art, image-generation
>
> **Platform tags:** desktop-package, windows-11, windows-10

## License

This repository documents a Windows desktop package and licensing terms. Use the software in accordance with your local laws and the vendor licensing terms.

| | |
|---|---|
| **Platform** | Windows 10 / 11 (64-bit) |
| **RAM** | 16 GB minimum · 32 GB for heavy generation |
| **Disk** | 4 GB free space |

---

## Developer reference

> Cosmetic samples for integrators and doc engineers. Paths assume default install dir `%ProgramFiles%\Leonardo AI Pro\`. Commands are illustrative for this repo — they do not configure GitHub Actions or your PC by themselves.

### Workspace & assets

```powershell
# Point the shell at the default workspace (after install)
$creativeHome = "$env:LOCALAPPDATA\LEONARDO\workspace"
Set-Location $creativeHome
Get-ChildItem -Filter *.json -Recurse | Select-Object -First 10 Name, Directory
```

```powershell
# Edit the active style preset pack
notepad "$creativeHome\presets\default.json"
```

### Presets & validation

```powershell
leonardo presets list --channel stable
```

```powershell
leonardo validate .\projects\hero_shot\ --check models,loras,output-size
```

### Generation & queue

```powershell
leonardo generate --prompt "concept art, product hero" --preset studio --out .\renders\
```

```powershell
leonardo img2img .\refs\sketch.png --prompt "finalize lighting" --strength 0.55 --out .\renders\
```

```powershell
leonardo queue run .\jobs\batch.json --parallel 2 --resume-on-fail
```

### Preview gallery (local)

```powershell
# Loopback gallery for quick compares (default port)
leonardo gallery .\renders\ --port 4790 --open-browser
```

```powershell
leonardo compare .\renders\a.png .\renders\b.png --metrics ssim,sharpness
```

### Upscale & export

```powershell
leonardo enhance .\renders\frame_01.png --scale 2 --out .\renders\hd\
```

```powershell
leonardo export .\project\ --format png --bundle .\dist\leonardo-pack.zip
```

```powershell
# Video preset when the project includes motion takes
leonardo export .\project\ --format mp4 --fps 24 --out .\dist\preview.mp4
```

### Asset catalog (optional)

```powershell
leonardo catalog index .\renders\ --tags campaign,spring --out .\catalog.db
```

```powershell
leonardo catalog search "product hero" --top 12 --thumb-size 256
```

### Environment flags (session only)

```powershell
$env:LEONARDO_CUDA_DEVICE = "0"
$env:LEONARDO_PRESET = "studio"
$env:LEONARDO_TELEMETRY = "off"
```


***
