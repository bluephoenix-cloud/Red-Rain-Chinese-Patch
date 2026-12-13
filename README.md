# 《Red Rain》简体中文补丁 v1.3
《红雨(Red Rain)》的非官方简体中文补丁。

适用于 [Steam Windows 版](https://store.steampowered.com/app/4087210/Red_Rain/)，Build 26117338。非官方汉化。

**[下载安装包](https://github.com/bluephoenix-cloud/Red-Rain-Chinese-Patch/releases/download/v1.3/RedRain-ZH-1.3.zip)**　[SHA-256 校验文件](https://github.com/bluephoenix-cloud/Red-Rain-Chinese-Patch/releases/download/v1.3/RedRain-ZH-1.3.zip.sha256)　[发布页](https://github.com/bluephoenix-cloud/Red-Rain-Chinese-Patch/releases/tag/v1.3)

## 安装与升级

1. 退出游戏，下载并解压 RedRain-ZH-1.3.zip，运行 RedRain-ZH.exe。请预留约 500 MB 空间。安装器依赖 .NET Framework 4.8，未做数字签名。
2. 确认自动识别的目录。如果未找到游戏，点击“浏览…”或粘贴包含 RedRain.exe 和 data.solarus 的目录。
3. 点击“检查状态”，版本匹配后点击“安装汉化”。
4. 从 Steam 启动，英文入口会显示简体中文。续玩时选“继续游戏”，确认“新游戏”会覆盖原存档。

## 校验与恢复

下载后可在 PowerShell 中运行以下命令，将结果与校验文件中的 SHA-256 比对。

```powershell
Get-FileHash .\RedRain-ZH-1.3.zip -Algorithm SHA256
```

安装后可随时检查状态。请保留游戏目录中的 data.solarus.rrzh-original 和 data.solarus.rrzh-sha256。需要还原时，退出游戏，打开安装器并点击“恢复原版”。建议在游戏更新前还原。安装器不修改存档和设置。

## 实机画面

以下为隔离测试副本的游戏内截帧。

![中文主菜单](01.png)

![剧情对话](02.png)

![剧情对话](03.png)

![剧情对话](04.png)

## 覆盖与测试

汉化包括对白、教程、操作说明、菜单、开场提示和片尾文字。保留主标题标识、人员姓名、按键、品牌和原有声音。初译为GPT-6.3-astra high，校对为GPT-6.3-astra xhigh，本人已对文本进行了人工校对和实机测试。

## 版权与免责声明

1. 本补丁仅供学习与交流使用，不得用于任何商业用途，请在已购买正版游戏的前提下使用。
2. 游戏文本及资源的版权归开发者/发行商所有。中文译文采用 CC BY-NC 4.0（署名－非商业性使用 4.0 国际）。字体使用 Fusion Pixel Font 12px Proportional zh-Hans，遵循 SIL Open Font License 1.1。如有侵权，请联系移除。
3. 本汉化包为非官方汉化程序，对于使用汉化包而造成的任何损失，本人不负任何责任。
4. 您肯定已经详细阅读并已理解本协议，并同意严格遵守免责声明的各条款和条件。如不同意，请勿使用。
