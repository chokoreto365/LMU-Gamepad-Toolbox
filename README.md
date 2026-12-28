**简体中文** ｜ [English](./README.en.md)

# LMU 手柄工具箱

**为 Le Mans Ultimate 手柄玩家做的一套四合一工具箱：转向修正、扳机震动、车顶视角、扳机无死区。**
免费使用，内置中文 / 英文界面；单文件主程序双击即可运行，转向与车顶组件按需下载、按模块自动更新。

**[下载 Windows x64 主程序（永远是最新版）](https://github.com/chokoreto365/LMU-Gamepad-Toolbox/releases/latest/download/LMU-Toolbox.exe)** · [所有版本](https://github.com/chokoreto365/LMU-Gamepad-Toolbox/releases) · [☕ 支持作者](#支持作者)

<img src="zh.png" width="510" alt="LMU 手柄工具箱中文界面">

## 四个工具

| 页签 | 功能 | 首次使用 |
| --- | --- | --- |
| **扳机震动** | 根据游戏遥测在刹车滑移/抱死风险、油门空转/侧滑时给扳机震动提示。支持刹车/油门独立强度、圆滑波/持续峰值、交换左右扳机、自定义全局停振快捷键等。 | **已内置，离线直接用** |
| **转向修正** | 在使用手柄进行线上比赛时，车辆发生碰撞后可能会导致方向盘中心发生偏移，使车辆在直线上无法保持直行。这个工具可以记录当前的直行方向，并持续对手柄转向输入进行修正，让手柄可以在不控制摇杆情况下使车辆保持直线行驶。 | 点进页签一键在线下载（约 9.7 MB），也可导入本地 `zip` |
| **车顶视角** | 一键为车型安装车顶视角，支持自动识别车型（内置常见 35 款车型）与工具内可视化调整相机、重载赛道会话生效，保留后视镜与辅助线，不用手动改文件名或打包替换目录。 | 点进页签一键在线下载（约 218 MB 数据包，之后不重复下载），也可导入本地 `zip` |
| **扳机无死区** | 消除油门、刹车扳机前段死区，附带配置检查、一键撤销还原与状态监控。 | **已内置脚本，离线直接用** |

组件统一安装在 `%LOCALAPPDATA%\LMUToolbox\modules\`（纯英文路径），不会在 LMU 游戏目录里散落文件。

## 转向修正工具说明

在使用手柄进行线上比赛时，车辆发生碰撞后可能会导致方向盘中心发生偏移，使车辆在直线上无法保持直行。这个工具可以记录当前的直行方向，并持续对手柄转向输入进行修正，让车辆恢复稳定的直线行驶状态。

- 软件内「转向修正」页右上角提供 **「工具用途」** 按钮，可随时查看这段说明（中英文界面均已适配）。
- 首次使用需按页面提示确认安装 [ViGEmBus](https://github.com/nefarius/ViGEmBus/releases) 虚拟手柄驱动。
- 使用转向转发时，建议在 Steam 中右键 LMU → 属性 → 控制器，将 **Steam Input** 设为「禁用」，避免实体手柄抢占 XInput 槽位；停止转发后若游戏未识别手柄，重新插拔一次即可。
- 若配置了 HidHide 白名单/过滤，请放行转向子程序路径：`%LOCALAPPDATA%\LMUToolbox\modules\steering\Steering.exe`。

## 首次运行提示（SmartScreen）

本工具为免费非官方社区作品，未购买代码签名证书。首次从浏览器下载并运行 `LMU-Toolbox.exe` 时，Windows 可能弹出蓝色提示「Windows 已保护你的电脑」（Microsoft Defender SmartScreen 阻止了无法识别的应用启动）。这不是病毒提示，可按以下方式运行：

1. 点击提示窗口中的 **「更多信息」**，再点击 **「仍要运行」**。
2. 或右键 `LMU-Toolbox.exe` → **属性** → 勾选底部的 **「解除锁定」** → 确定后再运行。
3. 或在 PowerShell 中执行 `Unblock-File -LiteralPath "下载路径\LMU-Toolbox.exe"` 后再运行。

彻底消除该提示需要购买受信任的代码签名证书，当前免费版本暂未签名，请从本仓库 Releases 页面下载。

## 快速上手

1. 下载上面的 **`LMU-Toolbox.exe`**，双击运行并同意管理员权限（UAC，处理手柄驱动与系统设置需要）。
   - 在 Releases 页面下载时请注意：**普通玩家只下 `LMU-Toolbox.exe` 就够了**；页面里的 `lmu-toolbox-*.zip` 是软件内部按需下载的模块包，不需要手动下载。
2. 想用转向修正或车顶视角：第一次点进对应页签，点击 **「一键下载组件」** 等待下载完成即可；没网时也可以在 Releases 页单独下载对应的 `steering` / `roof` zip 包，在页内点 **「导入本地 zip」** 离线安装。
3. 软件界面右上角可随时切换 **中文 / EN**。

## 自动更新（只更新有改动的那个工具）

- 点击软件底部 **「组件更新」** 按钮，打开组件与更新窗口（默认更新源已内置为本仓库，无需手动填写）。
- 点击 **「检查更新」** 或 **「全部更新」**：
  - 各模块按压缩包 **SHA256** 独立比对，内容没变化的模块直接显示绿色「已是最新」，不会重复下载车顶大包；
  - 更新转向模块时会自动保留你的转向参数配置文件（`settings.json` 等）；
  - 若主程序本身有新版，确认后会自动替换 exe 并重新启动；
  - 正在输出震动、正在转向转发或车顶正在运行时，会先安全停止再更新。

## 界面预览

| 车顶视角（含作者栏） | 扳机无死区（含作者栏） |
| :---: | :---: |
| <img src="screenshots/roof.png" width="320" alt="车顶视角界面"> | <img src="screenshots/deadzone.png" width="320" alt="扳机无死区界面"> |
| **转向修正** | **组件与自动更新** |
| <img src="screenshots/steering.png" width="320" alt="转向修正界面"> | <img src="screenshots/updates.png" width="320" alt="组件更新窗口"> |

## 兼容性与注意事项

- **运行环境**：Windows 10 / 11（x64），.NET Framework 4.8（Win10/11 通常已自带），需要管理员权限运行。
- **转向转发驱动**：转向修正依赖 [ViGEmBus 虚拟手柄驱动](https://github.com/nefarius/ViGEmBus/releases)，首次使用需安装一次（软件内有跳转按钮）。
- **Steam Input 与槽位**：使用转向转发时，建议在 Steam 中右键 LMU → 属性 → 控制器，将 Steam Input 设为 **禁用**，避免实体手柄抢占 XInput 槽位。停止转发后若游戏未识别手柄，重新插拔一次手柄即可。
- **HidHide 用户**：若你配置了 HidHide 白名单/过滤，请将转向子程序路径加入放行：
  `%LOCALAPPDATA%\LMUToolbox\modules\steering\Steering.exe`（路径固定，以后在线更新不用重设）。
- **扳机震动设备兼容**（沿用扳机震动模块的硬件说明，实际手感因硬件、固件及连接方式而异）：
  - **Xbox / GameInput**：需要支持扳机马达的设备；工具已内置官方 GameInput 运行库，无需另外安装。
  - **标准版 PS5 DualSense**：仅限 USB 有线，自适应扳机使用设备自身的震动效果。
  - **飞智黑武士 5 Pro 等飞智手柄**：固定按峰值输出，USB 或 2.4 GHz 二选一；觉得震感偏弱可试「持续峰值」。
  - 建议关闭游戏自带的手柄震动以免反馈叠加，不必关闭 ABS 或 TC。震动是风险提示，不是精确的剩余抓地力读数。

## 作者与鸣谢

- **工具箱作者 / 转向修正与扳机震动作者**：**搬罐帝** —— [B 站个人空间](https://b23.tv/pkHeYC8)
- **扳机震动特别鸣谢（灵感来源）**：**糖人强** —— [B 站个人空间](https://b23.tv/isTTmTX)
- **车顶视角原作**：**LOTTTEE** —— [B 站个人空间](https://b23.tv/oYBooKp)
- **扳机无死区方案作者**：**菠萝老鼠王** —— [B 站个人空间](https://b23.tv/x8EnrsR)
- **虚拟手柄驱动**：Nefarius [ViGEmBus](https://github.com/nefarius/ViGEmBus)。软件包内附带 SDL3、Python 运行时组件的原始许可文件。

## 支持作者

如果这套工具让你多跑了一圈好成绩，欢迎请我喝杯咖啡，陪我调好下一版。**所有功能免费使用，赞赏完全自愿。**

| 微信赞赏 | 支付宝 |
| :---: | :---: |
| <img src="support/wechat.png" width="210" alt="微信赞赏码"> | <img src="support/alipay.png" width="210" alt="支付宝收款码"> |

海外玩家可查看 [English 页面](README.en.md#support) 的扫码方式，也欢迎在 GitHub 给项目点一颗 ⭐。

## 问题反馈

欢迎通过 [Issues](https://github.com/chokoreto365/LMU-Gamepad-Toolbox/issues) 反馈问题。请附上软件版本、手柄型号、连接方式、车辆组别和复现步骤，不要附个人敏感信息。

此工具为非官方作品。仓库只发布程序和使用说明，不提供项目源码。
