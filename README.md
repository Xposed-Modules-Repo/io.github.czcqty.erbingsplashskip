# 二柄开屏跳过

跳过二柄 `com.diershoubing.erbing` 9.7.9（versionCode 185）的开屏广告，等顶部导航布局稳定后显示首页。

已在 Android 16、LSPosed 2.2.1（7912）和 Xposed API 102 上测试。安装 APK 后，在 LSPosed 中启用本模块并勾选二柄，再强行停止并重新打开二柄。如果还安装了包名为 `local.erbing.splashskip` 的早期测试版，请先停用旧模块。

[源码和问题反馈](https://github.com/czcqty/erbing-splash-skip)
