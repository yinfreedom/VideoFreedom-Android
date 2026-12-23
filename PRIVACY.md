# Video Freedom • Privacy and local storage / 隐私与本地存储

This notice covers the **v0.5.0-beta.2 Android APK** distributed here, package `app.videofit.offline`.

## English

- **Video processing.** Video Freedom uses the clips you choose in the Android picker or share to it. It reads video metadata and frames to estimate quality, prepare previews and create exports on your device. It leaves the originals unchanged.
- **Attachment allowance.** For other files selected in the allowance calculator, Video Freedom queries the size field. It does not open their contents or add them to the video share. You can enter a total instead.
- **Network.** This APK has no Android Internet permission, account system, analytics, advertising SDK or automatic feedback upload. Cloud-backed pickers and apps you choose for sharing or saving may use their own network access and policies.
- **Temporary results.** Previews and unsaved exports use local storage. Android may reclaim them. On subsequent app starts, Video Freedom tries to remove temporary files older than 24 hours. This is a cleanup attempt, not an exact expiry time. Saved exports are separate files you manage in your gallery or file manager.
- **Preferences.** The app stores your appearance settings, a processed copy of your optional photo background and any feedback draft you save. Remove the background in the skin editor and clear saved text in Feedback. Clearing app storage also removes private app data. It leaves independently saved exports in place.
- **Your choice to share.** Saving, copying or sharing text or video sends the selected content to the destination you choose. Feedback is text only. The app does not add your media to it. Issues posted on this public GitHub repository can be read by others. Please omit personal information, private media and credentials.

## 简体中文

本说明适用于这里分发的 **v0.5.0-beta.2 安卓安装包**，包名为 `app.videofit.offline`。

- **视频处理**  应用使用你在系统选择器选取或主动分享进来的视频，在设备上读取视频信息和画面，用于估计画质、预览和导出。原文件保持不变。
- **附件预算**  对于单独选来计算大小的附件，应用仅查询文件大小字段，不打开附件内容，也不会自动一起分享。也可以手动填写合计大小。
- **网络与第三方服务**  此安装包没有申请安卓互联网访问权限，无账号、统计、广告或自动上传反馈功能。云盘文件选择器、保存目标和接收分享的应用可能自行联网，适用各自的服务规则。
- **临时文件**  预览和未保存的成片会占用本地空间，系统可能回收。应用在后续启动时尝试清理超过 24 小时的临时文件，实际清理时间取决于何时再次启动。主动保存的成片由你在相册或文件管理器中管理。
- **个人设置**  应用在本机保存界面偏好、可选的个人背景处理副本和主动保存的反馈草稿。可在皮肤编辑器移除照片，在反馈页清空草稿。清除应用数据也会移除应用私有数据，另行保存的成片会保留。
- **主动分享**  保存、复制或分享时，所选内容会交给你指定的目标。反馈只包含文字，不会自动附带照片或视频。GitHub 公开仓库中的 Issues 可被他人查看，请勿提交身份信息、私人影像、密码或验证码。
