# Endfield PCB

## 祀（SI）双面工艺板 · V5.4

![祀 SI V5.4 正反面预览（左正右背）](si/v5.4/Duplex.png)

### 文件清单

| 文件 | 说明 |
| --- | --- |
| [`si/v5.4/SI-V5.4-Duplex-JLC.zip`](si/v5.4/SI-V5.4-Duplex-JLC.zip) | 嘉立创下单 Gerber 生产包（含 `SI.GKO`、`SI.GTL`、`SI.GBL`、`SI.GTS`、`SI.GTO`、`SI.GBO`、`SI.GBS`） |
| [`si/v5.4/SI-V5.4-Duplex.epro2`](si/v5.4/SI-V5.4-Duplex.epro2) | 立创 EDA 专业版工程文件 |
| [`si/v5.4/SI-V5.4-Duplex.svg`](si/v5.4/SI-V5.4-Duplex.svg) | 矢量分层图 |
| [`si/v5.4/Duplex.png`](si/v5.4/Duplex.png) | 正反双面渲染预览图（左正右背） |

### 规格与说明

- **板卡尺寸**：42 × 110 mm；挂绳铣槽 17.7 × 3.2 mm
- **嘉立创制板参数**：上传 `SI-V5.4-Duplex-JLC.zip`，双层 FR4、板厚 1.0 mm、白油黑字、沉金（ENIG），板面不加标志；确认内槽铣穿及细线印刷效果后再批量制作
- **NFC 贴片预留**：背面自左上角向右 21 mm、向下 63 mm 为贴片圆心，适配直径 25 mm 抗金属 NFC 贴纸（另购，无内置芯片）
- **SVG 查看说明**：按制板坐标绘制，默认隐藏背面与铜层；查看背面时隐藏正面、显示 `BackSilk` 和 `BackGold`，并将整板左右翻转
- **V5.4 变更与 DRC 说明**：仅移除手套区域的正面沉金开窗；V5.3 已通过 DRC，V5.4 未重新运行客户端 DRC
