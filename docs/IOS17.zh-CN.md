# Encore Lite 中文版（iOS 17）

本仓库基于 `0xkuj/Encore-Lite` 的 `ios17` 分支：在 iOS 17.0–17.3.1（rootless / RootHide）上运行需要 iOS 18 的 App Store 应用。
中文版在原版基础上补全并默认启用简体中文界面。

## 中文版改动

| 文件 | 内容 |
| --- | --- |
| `tweak/Localization.h` | 非英文系统（含简体/繁体中文）默认显示简体中文；补充 `ELReason` 错误原因中文映射 |
| `tweak/app/EncoreLite.m` | 日志导出摘要（`summary.txt`）的标签与状态值中文化 |
| `tweak/app/Info.plist` | 开发区域改为 `zh-Hans`，声明 `zh-Hans` / `en` 本地化，版本号 0.4.15 |
| `tweak/ios17/package/control` | 包名显示为「Encore Lite 中文版 (iOS 17)」，描述与说明中文化，版本 `0.4.15-zh1` |

控制 App 的 194 条界面文案原本已有完整 `zh-Hans.lproj/Localizable.strings`，保持格式占位符与换行一致。

## 功能

1. 安装后从 App Store 正常下载/安装需要 iOS 18 的应用（安装钩子对 App Store 上报 iOS 18.7）。
2. 打开 Encore Lite，对目标应用点「打补丁」；不会自动打补丁，应用更新后需重新打补丁。
3. 兼容库按系统版本分目录提供（17.0 / 17.1 / 17.2 / 17.3），只提供当前系统缺少的符号。

依赖：ElleKit、AppSync Unified、ldid、launchctl；仅支持 `iphoneos-arm64`（rootless）与 `iphoneos-arm64e`（RootHide），固件 17.0–17.3.1。

## 构建（需 Apple silicon Mac）

原项目构建脚本依赖 Xcode（`xcrun`、`swiftc`、`ldid`、`ipsw`）与 iOS 17.0/17.1/17.2/17.3/18.6 的 dyld shared cache，无法在 Linux 上完成：

```sh
scripts/modern/swiftrt/fetch_sources.sh
ipsw extract --dyld --dyld-arch arm64e --remote <iOS 17.x / 18.6 .ipsw>
python3 tweak/ios17/reference.py 17.0 <cache dir>   # 17.1 / 17.2 / 17.3 / 18.6 同理
python3 tweak/ios17/build_compat.py 17.0            # 17.1 / 17.2 / 17.3 同理
python3 tweak/ios17/package.py --roothide           # RootHide：build/ios17/dev.px86.encore-lite17_0.4.15-zh1_iphoneos-arm64e.deb
```

## 使用与排错

- 安装 deb 后需重启一次 SpringBoard（或重新登录）。
- 日志：`/var/log/encore-patch.log`；控制 App 内可查看运行日志、崩溃报告并导出日志压缩包。
- `encore-patch list / patch <bundle id> / restore <bundle id>` 可在终端完成同样操作。
