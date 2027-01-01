# OpenRadioRelease

云电台（OpenRadio）APK 分发与更新接口仓库。

- 应用源码仓库：https://github.com/Zhangxml/OpenRadio
- 远端电台目录：`https://raw.githubusercontent.com/Zhangxml/OpenRadioRelease/main/stations.json`（含 `version` 与 `stations`，App 每次启动请求，版本号不同才覆盖本地缓存）
- 应用内更新检查地址（raw 静态文件，不经过 GitHub API，也不依赖 release-assets 域名）：
  `https://raw.githubusercontent.com/Zhangxml/OpenRadioRelease/main/update.json`
- APK 下载地址示例：
  `https://raw.githubusercontent.com/Zhangxml/OpenRadioRelease/main/OpenRadio-v3.6.apk`
- 同时保留 GitHub Releases（tag `vX.Y`）作为版本归档；但部分移动网络无法访问 `release-assets.githubusercontent.com`，应用内更新以仓库 main 分支的 raw 文件为准。

## update.json 示例

```json
{
  "versionCode": 18,
  "versionName": "3.6",
  "apkUrl": "https://raw.githubusercontent.com/Zhangxml/OpenRadioRelease/main/OpenRadio-v3.6.apk",
  "size": 1540957,
  "sha256": "<64 位小写十六进制 SHA-256>",
  "changelog": "1. 新增应用内检查更新与安装\n2. 其他改进"
}
```

## 签名说明

- 当前分发的 `OpenRadio-v3.6.apk` 为 release 签名（`CN=OpenRadio`，开启 R8 混淆与资源压缩），与早期 debug 签名包不兼容，已安装 debug 版的设备需先卸载再安装。
