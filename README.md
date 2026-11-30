<p align="center">
  <img src="assets/icon.png" width="120" alt="Photex Studio icon">
</p>

<h1 align="center">Photex Studio</h1>

<p align="center"><b>An AI-first video editor.</b> Edit by talking to Claude, Gemini, GPT or Ollama,<br>
and generate new shots with Seedance and Gemini Omni, all in one desktop app.</p>

<p align="center">
  <a href="https://github.com/photexnp/photex-studio-releases/releases/latest"><b>⬇ Download the latest version</b></a>
</p>

![Photex Studio](assets/screenshot.png)

## Download

| System | Installer |
|---|---|
| **macOS** (Apple silicon, M1 or later) | [`Photex.Studio-1.2.0.dmg`](https://github.com/photexnp/photex-studio-releases/releases/download/v1.2.0/Photex.Studio-1.2.0.dmg) |
| **Windows** 10 / 11 | [`Photex.Studio-1.2.0.msi`](https://github.com/photexnp/photex-studio-releases/releases/download/v1.2.0/Photex.Studio-1.2.0.msi) |
| **Ubuntu / Debian** (64-bit) | [`photex-studio_1.2.0_amd64.deb`](https://github.com/photexnp/photex-studio-releases/releases/download/v1.2.0/photex-studio_1.2.0_amd64.deb) |

Every version is listed on the [Releases page](https://github.com/photexnp/photex-studio-releases/releases).

## Install

**macOS:** open the `.dmg` and drag **Photex Studio** into **Applications**. The first time you open it,
right-click the app and choose **Open**, then **Open** again (the app isn't notarized by Apple yet).
Install FFmpeg with `brew install ffmpeg`.

**Windows:** run the `.msi`. If SmartScreen appears, click **More info → Run anyway**. Photex Studio installs
for your user account and adds Start-menu and desktop shortcuts. Install FFmpeg with `winget install Gyan.FFmpeg`.

**Ubuntu / Debian:**
```bash
sudo apt install ./photex-studio_1.2.0_amd64.deb
```
This also installs FFmpeg. Photex Studio appears in your app menu under **Sound & Video**.

Java is built in, so you don't need to install it.

## Features

- **Timeline editing:** a main track, overlay tracks for b-roll, picture-in-picture and logos, an audio track and captions. Trim, split, ripple delete, snapping and undo.
- **AI assistant:** ask in plain words: *"remove the silences"*, *"add captions"*, *"make it vertical"*, *"give it a cinematic look"*. Works with Claude, Gemini, OpenAI, Ollama (cloud or local) and any OpenAI-compatible service.
- **AI video generation:** Seedance (BytePlus ModelArk), Gemini Omni, fal.ai and Replicate.
- **Stories with the same cast:** add photos of your people and places once (or grab a frame from the timeline), then write what happens, one line per clip. Each clip continues from the last, so you can build longer videos with the same characters.
- **AI images:** create images from a prompt or edit photos ("make it sunset", "remove the car") with Google Nano Banana, Seedream or GPT Image.
- **Effects:** brightness, contrast, saturation, hue, sepia, blur, vignette, black & white, mirror and fades, with one-click looks.
- **Export:** H.264 MP4 with burned-in captions and an optional `.srt` file.

## Getting started

1. Open **Models** (top right) and paste the API keys you have. Each key is tested and its models load automatically.
2. Drag videos, photos or music into the media bin, then onto the timeline.
3. In **Generate**, add your **Cast**, write **What happens** (one line = one clip) and click **Create**.
4. Ask the **Assistant** for edits, fine-tune in **Inspector**, and **Export**.

Your videos, exports and projects are saved in **Documents › Photex Studio**. API keys stay on your
computer (in the macOS Keychain, or in a private file on Windows and Linux) and are sent only to the provider they belong to.

---

<p align="center">© 2026 <a href="https://photex.com.np">Photex</a></p>
