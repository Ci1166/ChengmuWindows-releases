# 成幕（Chengmu）发布仓

这里是成幕 Windows 的**发布与自动更新**仓库，源码在 [Ci1166/ChengmuWindows](https://github.com/Ci1166/ChengmuWindows)（私有）。

- 更新源：`https://github.com/Ci1166/ChengmuWindows-releases/releases/latest/download/latest.json`（已写进 `tauri.conf.json` 的 updater.endpoints）
- 安装包命名：`成幕_<version>_x64-setup.exe`，同一文件另有 ASCII 别名 `Chengmu_<version>_x64-setup.exe`（SHA256 一致）
- 状态（2026-12-31）：品牌批 B0 已在本地产出 0.2.1 的 exe 与 NSIS 包并做了独立启动验证，**尚未发布 release**；正式对外发布要等代码签名证书与 `TAURI_SIGNING_PRIVATE_KEY` 就位，否则 updater 无法签名校验。
- 本仓不存放源码，也不存放用户数据。

成幕——你说，它成幕。