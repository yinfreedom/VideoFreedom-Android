# Video Freedom 安卓版 · 视频压缩与 MP4 转换

**[下载安卓安装包 · v0.5.0-beta.2](https://github.com/yinfreedom/VideoFreedom-Android/releases/download/v0.5.0-beta.2/VideoFreedom-0.5.0-beta.2.apk)**　·　[发布说明与校验文件](https://github.com/yinfreedom/VideoFreedom-Android/releases/tag/v0.5.0-beta.2)　·　[提交反馈](https://github.com/yinfreedom/VideoFreedom-Android/issues/new/choose)

[English](README.md) · [隐私说明](PRIVACY.md) · [第三方组件](NOTICES.md)

![星图旅人、绯红琉璃与日蚀骑士三种界面效果](images/VideoFreedom-wide-zh.png)

**一次选 1 到 3 段视频，设一个合计上限，每段分别导出为 MP4。**

假设一次能发送 25 MB，照片已经占了 2.17 MB，再预留 1 MB。Video Freedom 会算出视频还可以用 **21.83 MB**，自动分配给几段视频，导出后再核对总大小。

## 下载预览版

打开本仓库的 **Releases**，找到 **v0.5.0-beta.2**，在 **Assets** 里下载 **`VideoFreedom-0.5.0-beta.2.apk`**。需要 Android 8.0 或更高版本。GitHub 自动生成的 ZIP 和 TAR 包只包含本仓库的介绍和配套资料。

免费使用，无广告、无水印，无需注册。视频在手机本地处理。这里提供安装包、说明和问题反馈，应用源码暂未公开。

## 第一次使用

1. 选择 1 到 3 段普通 SDR 视频。建议先用 H.264 编码的 MP4 或兼容的 MOV 试试。原视频会保留。
2. 设置合计上限。还要发照片或文档时，点「附件预算」，选择附件自动计算大小，也可以手动填写。发送时请自行添加这些附件。如果平台会计入邮件编码等开销，可以多留一些空间。
3. 查看画质预估，拿不准时先试压一个短片段。完整导出时请让应用留在前台。
4. 点「对比」查看原片和成片的差别。需要保留就点「保存到手机」，也可以直接分享。

还可以关闭大小上限，只转换为 MP4，或统一去掉声音。支持中文、英文、个人照片背景和玻璃效果调节。皮肤不会出现在成片里。

<p align="center">
  <img src="images/home-zh.png" width="23%" alt="选择视频">
  <img src="images/budget-zh.png" width="23%" alt="扣除其他附件的大小">
  <img src="images/output-zh.png" width="23%" alt="三个文件共 19.75 MB">
  <img src="images/skins-zh.png" width="23%" alt="皮肤和自定义背景">
</p>

## 用照片定制皮肤

海报中央是应用内置的「绯红琉璃」。左侧的 [星图旅人](wallpapers/Star-Atlas.png) 和右侧的 [日蚀骑士](wallpapers/Eclipse-Knight.png) 是两张可选的原创示例背景，使用 AI 生成。你也可以用自己的照片。

1. 打开图片并将原图保存到手机。进入应用，点 **皮肤 → 选择照片**。
2. 选一张图片，应用会自动匹配颜色。海报使用 53% 玻璃透明度和 55% 模糊程度。
3. 点 **应用设置**。随时可以切回内置皮肤，或重新选择照片。

应用只保存一张当前自定义背景的处理副本。切换背景不会改变视频画面。

## 目前的限制

- 1 MB 等于 1,000,000 字节。视频合计上限可设为 1 至 2,000 MB。超限时应用会重试一次，仍超限会提示调高上限或减少视频数量。
- 一次 Android 15 模拟器实测中，三段测试视频从 **41.49 MB** 变成了 **19.75 MB**，小于 **21.83 MB** 的可用额度。实际结果取决于素材和手机编码器。
- 画质预估仅供参考。暂不支持 HDR、杜比视界、多音轨或字幕保留，以及后台中断后恢复。不同手机支持的格式有差异。
- Android 10 及以上保存到 `Movies/VideoFreedom`，Android 8 至 9 可选择保存文件夹。临时结果可能被清理，请及时保存。

## 校验与反馈

Windows 用户可在下载文件夹打开 PowerShell，执行以下命令，把结果与发布页的 `SHA256SUMS.txt` 核对。

```powershell
Get-FileHash .\VideoFreedom-0.5.0-beta.2.apk -Algorithm SHA256
```

| v0.5.0-beta.2 | SHA-256 |
| --- | --- |
| 安装包 | `d5d70f8cb84c2af695b462e2bda005b0cf6e9e9bc9f60424cc389e36ead1df47` |
| 签名证书 | `11488873de771c6ceef11c3a3047759ce91637efd08942ee382efeae72b81a38` |

通过 [GitHub Issues](https://github.com/yinfreedom/VideoFreedom-Android/issues/new/choose) 提交反馈，也可以用应用里的「反馈」整理文字后复制过来。请写明应用版本、安卓版本、视频格式、上限和结果。公开反馈请去掉个人信息，无需上传原视频。
