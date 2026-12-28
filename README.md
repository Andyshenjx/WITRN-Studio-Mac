<p align="center"><img src="icon.png" width="120" alt="K2 Studio 图标"></p>

# 维简 Studio Mac 上位机｜WITRN K2 支持 DFU 固件升级、开机图更换和虚拟 E-Marker 管理

**WITRN USB 功率表的原生 macOS 上位机**

**支持 WITRN K2、U3、C5 等型号。** [查看各型号功能与验证状态](https://andyshenjx.github.io/WITRN-Studio-Mac/compatibility.html)

在 Mac 上查看电压、电流与功率曲线，记录充电过程并对比 CSV 数据。连接 WITRN K2 后，还能捕获和解码 USB PD 报文、通过 DFU 升级固件、更换开机图，以及读取、编辑和写入虚拟 E-Marker（E-Mark）配置。

作者：[Andyshenjx](https://github.com/Andyshenjx) · **LGPL-3.0-or-later** · **macOS 14+**

> 本项目是独立开发的第三方工具，与 WITRN / 维简官方无关联，未获官方授权或背书。相关名称、商标与图标归各自权利人所有。

## WITRN K2 设备维护

维简 Studio 3.11.0 在 Mac 上提供三项 K2 维护功能。设备写入需要进入 K2 DFU 模式并核对身份。

- [DFU 固件升级](https://andyshenjx.github.io/WITRN-Studio-Mac/features.html#firmware)支持本地固件检查、备份、刷写、读回校验与恢复。
- [开机图更换](https://andyshenjx.github.io/WITRN-Studio-Mac/features.html#startup-image)可单独编辑并写入 235 × 235 的启动画面。
- [虚拟 E-Marker（E-Mark）管理](https://andyshenjx.github.io/WITRN-Studio-Mac/features.html#emarker)支持离线编辑、导入导出，以及 K2 配置读取、备份与写入。

## 界面展示

### 应用示例

![应用示例](app%E7%A4%BA%E4%BE%8B.png)

### 两条记录对比

![两条记录对比](%E4%B8%A4%E6%9D%A1%E8%AE%B0%E5%BD%95%E5%AF%B9%E6%AF%94.png)

*图中曲线和统计值为模拟数据，仅用于展示对比功能。*

### 表盘布局编辑

![表盘布局编辑](%E8%A1%A8%E7%9B%98%E5%B8%83%E5%B1%80%E7%BC%96%E8%BE%91.png)

### 表盘背景编辑

![表盘背景编辑](%E8%A1%A8%E7%9B%98%E8%83%8C%E6%99%AF%E7%BC%96%E8%BE%91.png)

## 下载与开始使用

前往 [GitHub Releases](https://github.com/Andyshenjx/WITRN-Studio-Mac/releases) 下载 Mac 版 ZIP，解压后将「维简 Studio.app」放入「应用程序」文件夹。

- 3.11.0 支持 **Apple Silicon 和 Intel Mac**，需要 **macOS 14 或更新版本**。
- 当前未提供 Developer ID 公证发行保证。若 macOS 阻止打开，请先核对下载来源，再按系统提示在「系统设置 → 隐私与安全性」中处理。
- 用数据线连接 USB电流表 的独立 HID 接口，在「设备」页选择并连接设备。
- PD 抓包需要设备端启用「PD 联机开关」，具体要求请参阅[官方 K2 说明书](https://www.witrn.com/?p=2105)。


## 功能

| 模块 | 能力 |
| --- | --- |
| 实时测量 | 电压、电流、功率、D+/D−、CC1/CC2、温度原值；本次测量与设备累计容量 |
| 曲线浏览 | 多指标叠加、独立刻度、冻结、光标读数、全程导航、缩放和平移 |
| 文件记录 | CSV 持续保存、暂停与继续、记录间隔和自动停止条件 |
| 历史分析 | 导入 WITRN 官方四列 CSV / 本软件 CSV，全程与区间统计、容量和能量积分 |
| PD 抓包 | 连接后自动保存、筛选、搜索、报文详情、原始十六进制、K2PD 保存与重放 |
| PD 解码 | 常见控制消息、PDO/RDO、PPS、基础 Structured VDM、扩展消息重组与 EPR Capabilities |
| 个性化（2.0.0 新增） | 表盘与开机图编辑、图片适配、布局预览、资源库、工程保存及资源导出与写入 |
| K2 固件升级 | 本地固件检查、DFU 检测、备份与恢复、擦写及读回校验（单台 K2，固件 5.8） |
| Mac 体验 | SwiftUI 原生界面、深浅外观、主题色、快捷键、拖放导入与自选保存目录 |

完整操作说明、数据计算规则和快捷键见 [使用指南](USER_GUIDE.md)。

## 兼容设备

| 设备 | 支持情况 |
| --- | --- |
| **WITRN / 维简 K2** | USB HID 实时测量与 PD 抓包, DFU 固件升级、表盘编辑、开机图更换、虚拟 E-Marker 读写 |
| U3 | 测量与 CSV，待实机验证 |
| C4 / C4L / C5 | 测量、CSV 和表盘编辑，表盘写入需固件 3.0 起，待实机验证 |
| 其他型号 | [查看完整功能矩阵](https://andyshenjx.github.io/WITRN-Studio-Mac/compatibility.html#matrix) |

请使用支持数据传输的 USB 线连接 K2 的独立 HID 接口；PD 抓包需在设备端启用「PD 联机开关」。
当前发布包适用于 **Apple Silicon 和 Intel Mac，macOS 14 或更新版本**。型号适配范围不代表所有固件均已验证。

## 功能边界
- 正常测量与抓包只接收 HID 输入；固件与个性化维护使用独立 DFU 模式写入，与测量和抓包互斥。不发送诱骗命令或 Feature Report。
- 一台 K2 完成过一次 5.8 固件刷写，双遍备份一致，完整读回校验通过。表盘、开机图和虚拟 E-Marker 配置也有单台 K2 写入及读回校验记录。其他硬件和固件版本未测。
- 上述三项维护功能的设备操作仅面向 K2，C4 / C4L / C5 另有表盘写入功能，不提供设备内部设置或设备内部历史记录读取。
- 详见[设备维护指南](https://andyshenjx.github.io/WITRN-Studio-Mac/guide.html#k2-maintenance)。
- PD 解码保留原始报文；CRC 未校验，缺少上下文时不猜测 RDO 物理量。
- 图表预览有抽稀和缓存上限，精确区间统计读取完整记录文件。

## 致谢与开源协议

协议实现参考 JohnScotttt / JohnScott 的 [WITRN_HID_API](https://github.com/JohnScotttt/WITRN_HID_API) 与 [USB_PD_Parser_API_Py](https://github.com/JohnScotttt/USB_PD_Parser_API_Py)；
具体来源、改编范围和品牌资源说明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

代码采用 **LGPL-3.0-or-later**，许可证见 [LICENSE](LICENSE) 与 [COPYING](COPYING)。品牌资源不属于本项目 LGPL 授权范围。

## 赞赏

如果这个工具对你有帮助，可以自愿赞赏支持维护。赞赏不影响任何功能。

<img src="andy-support.jpg" width="360" alt="Andy 的赞赏码">

## 反馈与免责声明

欢迎通过 [Issues](https://github.com/Andyshenjx/K2-Studio/issues) 提交问题，注明 macOS 版本、Mac 芯片、K2 固件版本及复现步骤。分享记录前请自行检查设备序列号等信息。

本软件按许可证约定以「原样」提供，不附带担保。测量与协议解码结果需结合实际设备核对。

**商标声明：**「WEIJIAN / 维简」是其各自权利人的注册商标；WITRN 名称、标识及相关图标亦归各自权利人所有。本项目仅为说明适配设备而使用相关名称，不拥有这些商标，也不代表商标权利人。 此项目 为独立第三方项目，与上述品牌的商标权利人及官方团队无关联，未获其授权、认可或背书。
