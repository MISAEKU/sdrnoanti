# sdrnoanti

sdrnoanti

本仓库仅分发已编译产物，不包含源代码。

## 手动安装（必须）

Daily Routines 2.3.2.0 会校验插件安装来源，通过下方自定义仓库 **直接安装会报**
`当前插件来源自非指定第三方仓库，禁止加载`，所以请按下面步骤手动安装：

1. 退出游戏。
2. 打开 `%APPDATA%\XIVLauncherCN\installedPlugins\DailyRoutines\`。
3. 如果里面有 `2.3.3.1` 文件夹，把它重命名或移到别处备份（不要和 `2.3.2.0` 放在一起）。
4. 从 [Releases](https://github.com/MISAEKU/sdrnoanti/releases/tag/v2.3.2.0) 下载 `latest.zip`，
   解压到新建的 `%APPDATA%\XIVLauncherCN\installedPlugins\DailyRoutines\2.3.2.0\` 文件夹内
   （解压后 `DailyRoutines.json` 和 `DailyRoutines.dll` 要直接在这个文件夹里）。
5. 启动游戏，Dalamud 会加载 Daily Routines 2.3.2.0（保留了原插件 ID，之前的 DR 配置继续可用）。
6. 进游戏后打开 Daily Routines 设置 → 本地模块，填入安装目录下的 `DRLocalUnlock.dll`
   （即 `%APPDATA%\XIVLauncherCN\installedPlugins\DailyRoutines\2.3.2.0\DRLocalUnlock.dll`），
   启用「本地模块-权限解锁」即可。

> 仓库里的 `pluginmaster.json` 仅用于展示插件信息；请勿通过它在线安装。
> 想恢复官方新版时，删除 `2.3.2.0` 文件夹并把备份的 `2.3.3.1` 放回原位即可。
