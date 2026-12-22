# sdrnoanti

sdrnoanti

Dalamud 插件仓库清单：`https://raw.githubusercontent.com/MISAEKU/sdrnoanti/main/pluginmaster.json`

## 安装

1. 在 Dalamud 插件设置 → 自定义插件仓库 中点击「添加」，填入：
   `https://raw.githubusercontent.com/MISAEKU/sdrnoanti/main/pluginmaster.json`
2. 在插件列表中找到 `sdrnoanti` 并安装。
3. 如果已安装官方 Daily Routines（2.3.3.x），请先**禁用或卸载官方版**再启用 sdrnoanti——两者都提供日常功能且会注册相同的命令与热键，可能导致冲突。
4. 重新加载或重启游戏，勾选启用 `sdrnoanti` 即可。

## 说明

- sdrnoanti 是独立插件（InternalName `sdrnoanti`），内置 Daily Routines 2.3.2.0 及其依赖，受限模块解锁默认开启（可在插件安装目录的 `unlock-options.json` 中调整）。
- 本仓库只分发编译产物，不包含源代码。
- 日志：`%LOCALAPPDATA%\drmod-capsule\unlock.log`
