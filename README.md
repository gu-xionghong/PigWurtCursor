# PigWurtCursor

把猪人和沃特带到 Windows 桌面。猪人追烤肉串，沃特追榴莲。你点到哪儿，它们就伸手碰到哪儿。

**[下载 Windows x64 便携版](https://github.com/gu-xionghong/PigWurtCursor/releases/latest/download/PigWurtCursor-win-x64.zip)**　·　[版本说明和 SHA-256 校验值](https://github.com/gu-xionghong/PigWurtCursor/releases/latest)

![猪人追烤肉串，沃特追榴莲，两套效果并排演示](preview.gif)

两套效果装在同一个程序里，每次显示一个角色。免费、离线，无需注册或激活。

## 开始使用

1. 在 Windows 10 或 11 的 x64 电脑上下载 **PigWurtCursor-win-x64.zip**，选择“全部解压”。已包含 .NET 桌面运行环境。
2. 双击 **PigWurtCursor.exe**。默认是猪人。屏幕右下角的托盘图标可能收在向上的小箭头里。
3. 右键托盘图标，选择 **猪人** 或 **沃特**。还可以调大小、暂停、退出，或取消“配套鼠标”保留系统指针。选沃特时，“沃特道具”里还有鱼骨矛。

> 首个公开版本没有数字签名，Windows 可能提示发布者未知。请从本仓库 Releases 下载并核对校验值。遇到安全拦截时请保留系统防护。GitHub 自动生成的 Source code 压缩包不含程序。

## 可以试试

| 鼠标动作 | 桌面上的反应 |
| --- | --- |
| 移动、掉头 | 跟着跑，往上移动能看到背影 |
| 点击 | 猪蹄或指尖轻碰点击处 |
| 按住主键拖动 | 角色伸手帮你推。实际拖动仍由鼠标控制 |
| 松开按键，快速连续同向画两圈 | 头晕，缓一会儿就恢复 |
| 约 20 秒不动 | 猪人打盹，沃特吹鼻涕泡 |

## 退出与恢复

- 右键托盘图标选“退出”，程序会请求 Windows 重新加载原光标。完全退出后可直接删除解压目录。
- 开启配套鼠标时会临时更换当前会话的箭头和链接手形，另有一个同名辅助进程负责在主进程意外退出时恢复光标。请优先用托盘退出。
- 如两个进程同时异常终止、指针没有恢复，可按 Win + R 输入 `main.cpl`，在“指针”选项卡重新选择原方案并应用。
- 程序在本机读取指针位置和主键状态用于动画，不记录移动轨迹，不联网，不设开机自启。偏好保存在 `%APPDATA%\PigWurtCursor\settings.json`。
- 目前仅提供 Windows x64 版。公开包已完成本地绘制与动作模拟自检，尚未单独完成 Windows 实机验证。多屏、独占全屏及自定义光标方案的兼容性待更多验证。

## 创作说明

本项目为玩家自制的免费非官方同人作品，由作者独立发布，与 Klei Entertainment 无隶属或赞助关系。《饥荒》系列及相关角色权益归各自权利人所有。请参阅 [Klei 玩家创作指引](https://support.klei.com/hc/en-us/articles/360029880791-Player-Creation-Guidelines)。

本仓库用于发布成品和使用说明。程序所用 .NET、SkiaSharp 等组件的许可与第三方声明随下载包提供。
