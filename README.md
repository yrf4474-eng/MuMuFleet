# MuMuFleet

碧蓝航线舰队实力规划助手，适用于 64 位 Windows 和本机 MuMu 模拟器。可从已有的评分存档离线生成报告。

**[下载最新正式版](../../releases/latest)**　·　[版本记录](CHANGELOG.md)　·　[隐私说明](PRIVACY.md)　·　[反馈问题](../../issues)

## 首次使用

1. 在 Releases 的 Assets 中下载文件名以 `-win64.zip` 结尾的完整包。不要下载 Source code 或单独的 app、data 更新组件。
2. 完整解压到可写目录。已有评分存档可直接运行「生成长线规划.cmd」。
3. 需要本机登录采集时，请单独安装 [Npcap](https://npcap.com/)，启动一个 MuMu 实例，等待安卓桌面就绪。
4. 运行「环境检查.cmd」，通过后运行「启动采集.cmd」。也可在采集窗口点击「环境检查」查看结果和重新检查。等待显示“正在监听”再登录游戏。工具优先查找 MuMu 提供的 ADB，必要时可使用 [Android 官方 Platform-Tools](https://developer.android.com/tools/releases/platform-tools)。
5. 采集成功后可打开本次规划。手动规划可选择任意完整评分存档和资源预算。

## 报告内容

- 舰船及装备评分、突破、改造冲突、练级和觉醒收益。
- 逐舰配装、装备强化对比、槽位筛选、制作研发、开箱和溢出估算。
- 缺船与获取线索、库存与兑换测算、誓约收益。
- 筛选结果可导出 CSV。报告请用新版 Edge 或 Chrome 打开。

自动规划默认不限物资，功勋与特装原型来自同一次存档，缺失项不计入。评分和资源推演仅供参考，实际开放渠道、掉落和游戏内数值以国服为准。

## 更新

v1.0.0 可直接运行「版本管理.cmd」升级，已有存档仍可使用。

启动时可自动检查正式版，确认后才下载变化的组件。校验通过后重新打开工具生效。也可通过「版本管理.cmd」检查或回退。离线和 GitHub 限流时可继续使用原版本。运行环境大版本变更时请重新下载完整包。

首次下载后可运行 PowerShell 命令 `Get-FileHash -Algorithm SHA256 .\MuMuFleet-v1.1.0-win64.zip`，将结果与同一 Release 的 `SHA256SUMS.txt` 比较。其他版本请替换文件名。

## 数据与使用范围

这是非官方本地工具，仅用于本人获授权的设备、账号和游戏环境。工具不修改游戏客户端，不代为执行游戏操作。本仓库提供发布说明与发行包，开发源代码独立维护。编译后的 Python 字节码可以被分析，不构成源码保密保证。

游戏数据参考 [国服配置](https://github.com/AzurLaneTools/AzurLaneLuaScripts/tree/main/CN) 和 [碧蓝航线 Wiki](https://wiki.biligame.com/blhx/舰队实力)，详见包内第三方说明。第三方商标、组件与资料归各自权利人所有。
