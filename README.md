# Video Freedom for Android • Video compressor & MP4 converter

**[Download Android APK · v0.5.0-beta.2](https://github.com/yinfreedom/VideoFreedom-Android/releases/download/v0.5.0-beta.2/VideoFreedom-0.5.0-beta.2.apk)**　·　[Release notes & checksums](https://github.com/yinfreedom/VideoFreedom-Android/releases/tag/v0.5.0-beta.2)　·　[Feedback](https://github.com/yinfreedom/VideoFreedom-Android/issues/new/choose)

[简体中文](README.zh-CN.md) · [Privacy](PRIVACY.md) · [Third-party notices](NOTICES.md)

![Video Freedom with Star Atlas, Ruby Glass and Eclipse Knight backgrounds](images/VideoFreedom-wide-en.png)

**Fit up to three videos under one size limit. Keep each as a separate MP4.**

Say you can send 25 MB. A photo already takes up 2.17 MB and you want to leave 1 MB free. Video Freedom calculates the remaining **21.83 MB** and divides it across your videos. It checks the combined result before you share.

## Get the Android preview

Open **Releases** on this repository, select **v0.5.0-beta.2** and download **`VideoFreedom-0.5.0-beta.2.apk`** under **Assets**. Requires Android 8.0 or later. The ZIP and TAR archives contain this page and its supporting files. The APK is the installer.

Free to use. No ads, accounts or watermarks. Video Freedom processes your videos on your device. This repository hosts release downloads, documentation and issue reports. The app's source code is private.

## Try a batch

1. Choose one to three ordinary SDR clips. Start with H.264 in MP4 or a compatible MOV. The original files stay untouched.
2. Select a combined target or open **Attachments**. Enter the other files' size or select them to look up their sizes. You'll add those files yourself when sending. Set aside extra space if your service counts message encoding or other overhead.
3. Check the quality estimate. If you're unsure, try a short sample before exporting. Keep Video Freedom in the foreground while it works.
4. Compare the export against the original, then save or share. Save a copy before closing the app if you want to keep it.

You can also convert to MP4 without a size limit, mute audio, switch languages, or use your own photo as the background. Glass effects and skins stay in the interface.

<p align="center">
  <img src="images/home-en.png" width="23%" alt="Choose videos or browse files">
  <img src="images/budget-en.png" width="23%" alt="Subtract other attachments from a size limit">
  <img src="images/output-en.png" width="23%" alt="Three MP4 files total 19.75 MB">
  <img src="images/skins-en.png" width="23%" alt="Personal backgrounds and glass effects">
</p>

## Make it yours

The center phone shows **Ruby Glass**, a built-in skin. The other phones use two optional, AI-generated sample backgrounds. Download [Star Atlas](wallpapers/Star-Atlas.png) on the left or [Eclipse Knight](wallpapers/Eclipse-Knight.png) on the right, or use your own photo.

1. Save the image to your phone. Open **Skins → Use a photo**.
2. Choose an image to match the colors automatically. The screenshots use 53% glass transparency and 55% blur.
3. Tap **Apply**. Switch back to a built-in skin or select a different photo at any time.

The app stores one processed copy of the selected background. The skin only changes the interface. Your video stays free of overlays.

## What to expect

- 1 MB means 1,000,000 bytes. The combined video limit ranges from 1 to 2,000 MB. If a batch still exceeds its limit after one retry, Video Freedom asks you to change the limit or selection.
- In one Android 15 emulator test, three clips totaling **41.49 MB** exported to **19.75 MB** against a **21.83 MB** video allowance. Results vary with the content and device encoder.
- Quality estimates are approximate. Device codec support varies. Use SDR footage. HDR, Dolby Vision, preserving multiple audio tracks or subtitles, and resuming in the background are outside this preview.
- Android 10 and later save to `Movies/VideoFreedom`. On Android 8 and 9, choose a folder when prompted.

## Verify the APK

Compare the file's SHA-256 with `SHA256SUMS.txt` in the release. On Windows, run this from the download folder.

```powershell
Get-FileHash .\VideoFreedom-0.5.0-beta.2.apk -Algorithm SHA256
```

| v0.5.0-beta.2 | SHA-256 |
| --- | --- |
| APK | `d5d70f8cb84c2af695b462e2bda005b0cf6e9e9bc9f60424cc389e36ead1df47` |
| Signing certificate | `11488873de771c6ceef11c3a3047759ce91637efd08942ee382efeae72b81a38` |

## Tell us what happened

Open [an issue](https://github.com/yinfreedom/VideoFreedom-Android/issues/new/choose), or use **Feedback** in Video Freedom to prepare text and copy it. Include the app version, Android version, video format, limit and outcome. Issues are public. Please remove personal details and keep your original videos private.
