# 外设盲抽袋 · Blind Bag of PC Peripherals

在线访问 / Live: https://yueyuego.github.io/Blind-Bag-of-PC-Peripherals/

[中文](#中文) · [English](#english)

## 中文

整站就是一个 `index.html`，可直接在浏览器打开，不依赖服务器，不需要安装任何东西。

### 功能

- **网页驱动入口**：只收录提供网页端驱动的品牌，一键直达各家配置页；同一品牌另有客户端的也一并给出下载入口
- **识别本机设备**：通过 WebHID 读取已连接的键盘、鼠标、耳机，自动定位到对应品牌入口；按 VID/PID 匹配到具体型号，识别不到型号时回退到品牌
- **我的设备**：设备记录在浏览器本地，可改品类、可删除；支持手填品牌、手动添加无法识别的设备，并可导出 / 导入 JSON
- **抽取**：从已记录的设备里按键盘、鼠标、耳机各抽一件
- **中英文切换**：页头右上角的 `EN` / `中文` 可随时切换界面语言，选择会被记住

浏览器需支持 WebHID（Chrome / Edge）。线上访问用 HTTPS 即可；本地打开时建议用 `http://127.0.0.1` 而非 `file://`，这样设备授权会被浏览器记住，不必每次重新选择。

### 已支持的品牌

| 品牌 | 网页驱动 | 品类 |
| --- | --- | --- |
| ATK（VXE） | https://hub.atk.pro | 键盘、鼠标、耳机 |
| VGN | https://hub.vgnlab.com.cn/ | 键盘、鼠标、耳机 |
| 狼蛛 AULA | https://hub.aulacn.com | 键盘、鼠标 |
| 达尔优 DAREU | https://dr.dareu.com/ | 键盘、鼠标、耳机 |
| 雷柏 RAPOO | https://hub.rapoo.cn | 键盘、鼠标 |
| 前行者 EWEADN | https://www.eweadn.cn/driver | 键盘、鼠标、耳机 |
| 黑爵 AJAZZ | https://www.a-jazz.com/h-col-157.html | 键盘、鼠标 |
| 红龙 Redragon | https://www.redragonzone.cn/content/index/56 | 键盘、鼠标 |
| 高斯 GANSS | https://ganss.driveall.cn/ | 键盘 |
| 魔极客 MonsGeek | https://web.monsgeek.com/ | 键盘 |
| 美加狮 MAD CATZ | https://hub.fgg.com.cn | 键盘 |
| LEOBOG 莱奥伯格 | https://www.leobog.com/web-driven | 键盘、鼠标 |
| AKKO 艾酷 | https://hub.akkogear.com | 键盘、鼠标、耳机 |
| 迈从 MCHOSE | https://www.mchose.com.cn/#/connectDevice | 键盘、鼠标 |
| NuPhy | https://nuphyio.com | 键盘 |
| Keychron（Lemokey） | https://launcher.keychron.com | 键盘、鼠标 |
| Wooting | https://wootility.io | 键盘 |
| MelGeek | https://hive.melgeek.cn | 键盘 |
| IQUNIX | https://ez.iqunix.com | 键盘 |
| Arbiter Studio | https://app.arbiterstudio.com | 键盘 |
| Keyverse 无穹 | https://hub.infiverse.cn/ | 键盘 |

通用配置器（非品牌，供 QMK 键盘使用）：

| 工具 | 网页驱动 |
| --- | --- |
| VIA | https://usevia.app |
| Vial | https://vial.rocks |

共 21 个品牌，全部提供网页端驱动。

## English

The whole site is a single `index.html`. Open it in any browser — no server, nothing to install.

### Features

- **Web driver links**: only brands with a browser-based configurator are listed; each entry links straight to its web driver, plus the desktop client download where one exists
- **Detect my devices**: reads connected keyboards, mice and headsets over WebHID and points to the matching brand; matched to a specific model by VID/PID, falling back to the brand when the model is unknown
- **My devices**: records live in browser local storage — change the category, delete an entry, type a brand by hand to add a device that cannot be detected, and export / import as JSON
- **Draw**: picks one keyboard, one mouse and one headset from your recorded devices
- **Language switch**: toggle between Chinese and English from the header; the choice is remembered

Requires WebHID (Chrome / Edge). The hosted site runs over HTTPS; when opening the file locally, prefer `http://127.0.0.1` over `file://` so device permissions are remembered instead of being requested again each time.

### Supported brands

| Brand | Web driver | Category |
| --- | --- | --- |
| ATK (VXE) | https://hub.atk.pro | Keyboard, Mouse, Headset |
| VGN | https://hub.vgnlab.com.cn/ | Keyboard, Mouse, Headset |
| AULA | https://hub.aulacn.com | Keyboard, Mouse |
| DAREU | https://dr.dareu.com/ | Keyboard, Mouse, Headset |
| RAPOO | https://hub.rapoo.cn | Keyboard, Mouse |
| EWEADN | https://www.eweadn.cn/driver | Keyboard, Mouse, Headset |
| AJAZZ | https://www.a-jazz.com/h-col-157.html | Keyboard, Mouse |
| Redragon | https://www.redragonzone.cn/content/index/56 | Keyboard, Mouse |
| GANSS | https://ganss.driveall.cn/ | Keyboard |
| MonsGeek | https://web.monsgeek.com/ | Keyboard |
| MAD CATZ | https://hub.fgg.com.cn | Keyboard |
| LEOBOG | https://www.leobog.com/web-driven | Keyboard, Mouse |
| AKKO | https://hub.akkogear.com | Keyboard, Mouse, Headset |
| MCHOSE | https://www.mchose.com.cn/#/connectDevice | Keyboard, Mouse |
| NuPhy | https://nuphyio.com | Keyboard |
| Keychron (Lemokey) | https://launcher.keychron.com | Keyboard, Mouse |
| Wooting | https://wootility.io | Keyboard |
| MelGeek | https://hive.melgeek.cn | Keyboard |
| IQUNIX | https://ez.iqunix.com | Keyboard |
| Arbiter Studio | https://app.arbiterstudio.com | Keyboard |
| Keyverse | https://hub.infiverse.cn/ | Keyboard |

Generic configurators (not brands; for QMK keyboards):

| Tool | Web driver |
| --- | --- |
| VIA | https://usevia.app |
| Vial | https://vial.rocks |

21 brands in total, all with a web-based driver.
