# 小智 AI · 实时语音与多模态 AI 交互系统

（中文 | [English](README.md) | [日本語](README_ja.md)）

[![GitHub Stars](https://img.shields.io/github/stars/78/xiaozhi-esp32?style=social)](https://github.com/78/xiaozhi-esp32/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 介绍

📖 [小智 AI 教程与帮助](https://docs.xiaozhi.me/zh/)

👉 [人类：给 AI 装摄像头 vs AI：当场发现主人三天没洗头【bilibili】](https://www.bilibili.com/video/BV1bpjgzKEhd/)

👉 [手工打造你的 AI 女友，新手入门教程【bilibili】](https://www.bilibili.com/video/BV1XnmFYLEJN/)

**小智 AI（XiaoZhi AI）** 是一套面向智能硬件的实时语音与多模态 AI 交互系统，打通硬件终端、开放通信协议、[xiaozhi.me](https://xiaozhi.me) 云端智能体平台与设备/云端双侧 MCP 生态。终端通过标准化协议（生产环境默认 [MQTT + UDP](docs/mqtt-udp_zh.md) 加密音频流，开发调试支持 [WebSocket](docs/websocket_zh.md)）接入云端实时语音对话、情绪感知、声纹识别、声音复刻、长期记忆、知识库与视觉理解能力，可用于智能玩具、桌面陪伴机器人、智能家居与穿戴设备，并延伸出思澈（SiFli）、移远、Linux、Android 等跨芯片/跨平台客户端实现。

本仓库 [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) 是小智 AI 系统的**官方开源 ESP32 系列硬件端参考实现与通信协议规范仓库**：设备端负责离线唤醒、音频采集与端侧 AEC、Opus 编解码、屏幕表情、按需拍照上传及本地外设 MCP 控制；云端负责语音与视觉理解、大模型生成及外部工具编排。设备默认联网接入 [xiaozhi.me](https://xiaozhi.me) 官方服务，也可按本仓公开协议接入自建服务端。

**可以用来做：**

- 桌面语音助手、带屏幕表情的陪伴机器人
- 毛绒玩具、故事机等会说话的玩具，支持热点和 [BluFi](docs/blufi_zh.md) 两种 Wi-Fi 配网方式
- 具备 AEC 的硬件可实现实时全双工交互，详见[《音频处理与回声消除 AEC》](https://docs.xiaozhi.me/zh/development/audio-and-aec.html)
- 通过设备端 MCP 控制音量、灯光、电机、GPIO 等，通过云端 MCP 扩展智能家居控制等能力

**快速开始：**

- **还没选板** → [为小智选择硬件](https://docs.xiaozhi.me/zh/hardware/choosing-hardware.html)
- **已有开发板** → [按板型和屏幕规格查固件](https://docs.xiaozhi.me/zh/firmware/downloads.html)
- **想接自己的服务** → 查看通信协议（[MQTT + UDP](docs/mqtt-udp_zh.md) 生产环境默认 · [WebSocket](docs/websocket_zh.md) 开发与调试 · [OTA](docs/ota_zh.md)）

## 近期更新

- 项目现在要求 ESP-IDF v6.0.1 或以上版本，推荐使用 [ESP-IDF `release/v6.1`](https://github.com/espressif/esp-idf/tree/release/v6.1) 分支。不再支持 ESP-IDF 5.x。当前预编译固件下载清单见[最新发布页](https://github.com/78/xiaozhi-esp32/releases/latest)，其中 ESP32-S31 变体需要 IDF 6.1 或以上版本。
- MQTT 和 BluFi 加密已迁移到 PSA Crypto，同时完成了 IDF 6 组件拆分及第三方依赖兼容处理。
- 加固了音频流水线并发、MQTT/UDP 数据包校验和发布矩阵选择逻辑。
- 使用 ESP-SR 2.4.7 时，ESP32-P4 Rev1 和 Rev3 均支持 IDF 6。

### 已实现功能

- 支持 Wi-Fi、有线以太网、USB RNDIS，以及 ML307/EC801E 或 NT26 Cat.1 4G 网络；部分硬件支持 Wi-Fi 与 4G 切换
- 基于 [ESP-SR](https://github.com/espressif/esp-sr) 的离线语音唤醒，支持自定义唤醒词
- 支持两种通信传输方式：[MQTT + UDP](docs/mqtt-udp_zh.md)（生产环境默认）和 [WebSocket](docs/websocket_zh.md)（主要用于开发与调试）
- 采用 Opus 音频流，既支持传统的流式 ASR + LLM + TTS 方案，也支持 Realtime 端到端语音模型；具备 AEC 的硬件可实现实时全双工交互
- 声纹识别，识别当前说话人的身份 [3D Speaker](https://github.com/modelscope/3D-Speaker)
- OLED / LCD 显示屏，支持表情和丰富的情绪呈现；部分硬件支持摄像头视觉输入
- 电量显示与电源管理
- 提供 41 种界面语言；语音提示优先使用本地化资源，缺失时自动回退到英文
- 支持 ESP32、ESP32-C3、ESP32-C5、ESP32-C6、ESP32-S3、ESP32-S31、ESP32-P4 芯片平台
- 支持热点和 BluFi 两种 Wi-Fi 配网方式
- 通过设备端 MCP 实现设备控制（音量、灯光、电机、GPIO 等）
- 通过云端 MCP 扩展大模型能力（智能家居控制、PC桌面操作、知识搜索、邮件收发等）
- 自定义唤醒词、字体、表情与聊天背景，支持网页端在线修改 ([自定义Assets生成器](https://github.com/78/xiaozhi-assets-generator))

<img src="docs/mcp-based-graph.jpg" alt="通过MCP控制万物" width="320">

## 硬件

### 已适配的成品开发板（仅展示部分）

预编译固件下载清单请查看[最新发布页](https://github.com/78/xiaozhi-esp32/releases/latest)，板型核对方法见[查找支持的开发板与变体](https://docs.xiaozhi.me/zh/hardware/supported-boards.html)。需要查看各开发板音频输入格式的人，可查阅 [docs/audio-codec-input-audit.md](docs/audio-codec-input-audit.md)。

- <a href="https://oshwhub.com/li-chuang-kai-fa-ban/li-chuang-shi-zhan-pai-esp32-s3-kai-fa-ban" target="_blank" title="立创·实战派 ESP32-S3 开发板">立创·实战派 ESP32-S3 开发板</a>
- <a href="https://github.com/espressif/esp-box" target="_blank" title="乐鑫 ESP32-S3-BOX-3">乐鑫 ESP32-S3-BOX-3</a>
- <a href="https://docs.m5stack.com/zh_CN/core/CoreS3" target="_blank" title="M5Stack CoreS3">M5Stack CoreS3</a>
- <a href="https://docs.m5stack.com/en/atom/Atomic%20Echo%20Base" target="_blank" title="AtomS3R + Echo Base">M5Stack AtomS3R + Echo Base</a>
- <a href="https://gf.bilibili.com/item/detail/1108782064" target="_blank" title="神奇按钮 2.4">神奇按钮 2.4</a>
- <a href="https://www.waveshare.net/shop/ESP32-S3-Touch-AMOLED-1.8.htm" target="_blank" title="微雪电子 ESP32-S3-Touch-AMOLED-1.8">微雪电子 ESP32-S3-Touch-AMOLED-1.8</a>
- <a href="https://github.com/Xinyuan-LilyGO/T-Circle-S3" target="_blank" title="LILYGO T-Circle-S3">LILYGO T-Circle-S3</a>
- <a href="https://oshwhub.com/tenclass01/xmini_c3" target="_blank" title="虾哥 Mini C3">虾哥 Mini C3</a>
- <a href="https://oshwhub.com/movecall/cuican-ai-pendant-lights-up-y" target="_blank" title="Movecall CuiCan ESP32S3">璀璨·AI 吊坠</a>
- <a href="https://github.com/WMnologo/xingzhi-ai" target="_blank" title="无名科技Nologo-星智-1.54">无名科技 Nologo-星智-1.54TFT</a>
- <a href="https://www.seeedstudio.com/SenseCAP-Watcher-W1-A-p-5979.html" target="_blank" title="SenseCAP Watcher">SenseCAP Watcher</a>
- <a href="https://www.bilibili.com/video/BV1BHJtz6E2S/" target="_blank" title="ESP-HI 超低成本机器狗">ESP-HI 超低成本机器狗</a>

<div style="display: flex; justify-content: space-between;">
  <a href="docs/v1/lichuang-s3.jpg" target="_blank" title="立创·实战派 ESP32-S3 开发板">
    <img src="docs/v1/lichuang-s3.jpg" width="240" />
  </a>
  <a href="docs/v1/espbox3.jpg" target="_blank" title="乐鑫 ESP32-S3-BOX3">
    <img src="docs/v1/espbox3.jpg" width="240" />
  </a>
  <a href="docs/v1/m5cores3.jpg" target="_blank" title="M5Stack CoreS3">
    <img src="docs/v1/m5cores3.jpg" width="240" />
  </a>
  <a href="docs/v1/atoms3r.jpg" target="_blank" title="AtomS3R + Echo Base">
    <img src="docs/v1/atoms3r.jpg" width="240" />
  </a>
  <a href="docs/v1/magiclick.jpg" target="_blank" title="神奇按钮 2.4">
    <img src="docs/v1/magiclick.jpg" width="240" />
  </a>
  <a href="docs/v1/waveshare.jpg" target="_blank" title="微雪电子 ESP32-S3-Touch-AMOLED-1.8">
    <img src="docs/v1/waveshare.jpg" width="240" />
  </a>
  <a href="docs/v1/lilygo-t-circle-s3.jpg" target="_blank" title="LILYGO T-Circle-S3">
    <img src="docs/v1/lilygo-t-circle-s3.jpg" width="240" />
  </a>
  <a href="docs/v1/xmini-c3.jpg" target="_blank" title="虾哥 Mini C3">
    <img src="docs/v1/xmini-c3.jpg" width="240" />
  </a>
  <a href="docs/v1/movecall-cuican-esp32s3.jpg" target="_blank" title="CuiCan">
    <img src="docs/v1/movecall-cuican-esp32s3.jpg" width="240" />
  </a>
  <a href="docs/v1/wmnologo_xingzhi_1.54.jpg" target="_blank" title="无名科技Nologo-星智-1.54">
    <img src="docs/v1/wmnologo_xingzhi_1.54.jpg" width="240" />
  </a>
  <a href="docs/v1/sensecap_watcher.jpg" target="_blank" title="SenseCAP Watcher">
    <img src="docs/v1/sensecap_watcher.jpg" width="240" />
  </a>
  <a href="docs/v1/esp-hi.jpg" target="_blank" title="ESP-HI 超低成本机器狗">
    <img src="docs/v1/esp-hi.jpg" width="240" />
  </a>
</div>

### 面包板手工制作实践

按步骤搭建请参考：

👉 [ESP32-S3 面包板教程](https://docs.xiaozhi.me/zh/hardware/breadboard-esp32-s3.html)

面包板效果图如下：

![面包板效果图](docs/v1/wiring2.jpg)

## 软件

### 固件烧录

新手第一次操作建议先不要搭建开发环境，直接使用免开发环境烧录的固件。

固件默认接入 [xiaozhi.me](https://xiaozhi.me) 官方服务器，个人用户注册账号可以免费使用 Qwen 实时模型。

👉 [新手烧录固件教程](https://docs.xiaozhi.me/zh/firmware/flashing.html)

### 开发环境

- Cursor 或 VSCode
- 安装 ESP-IDF 插件。最低要求为 [ESP-IDF v6.0.1](https://github.com/espressif/esp-idf/releases/tag/v6.0.1)，推荐 [ESP-IDF `release/v6.1`](https://github.com/espressif/esp-idf/tree/release/v6.1) 分支。不再支持 ESP-IDF 5.x
- Linux 比 Windows 更好，编译速度快，也免去驱动问题的困扰
- 本项目使用 Google C++ 代码风格，提交代码时请确保符合规范

请使用 `release/v6.1` 分支，避免使用 `v6.1` 发布标签；该标签在 ESP32-C3 上存在 Wi-Fi 初始化失败的报告，详见 [#2344](https://github.com/78/xiaozhi-esp32/issues/2344)。切换 SDK 版本后，请在 ESP-IDF 目录执行 `git submodule update --init --recursive`，重新加载其 `export.sh`，并在本项目中执行 `idf.py fullclean` 后重新编译。

### 开发者文档

- [自定义开发板指南](docs/custom-board_zh.md) - 为小智 AI 适配与新增自定义开发板
- [音频服务架构说明（英文）](main/audio/README.md) - 端侧音频流水线、`AfeAudioEngine` / `LiteAudioEngine` 与通道布局
- [开发板音频输入通道核查表（英文）](docs/audio-codec-input-audit.md) - 各开发板麦克风与播放回采参考通道（`M` / `MR`）配置核查
- [OTA 配置、激活与固件升级接口](docs/ota_zh.md) - 设备引导 HTTP 接口及协议能力上报
- [MQTT + UDP 混合通信协议文档](docs/mqtt-udp_zh.md) - 生产环境默认的控制与加密音频流传输协议
- [MQTT + UDP 连通性探测扩展规范](docs/mqtt-udp-probe_zh.md) - 客户端发起的认证 UDP 双向可达性探测（`udp_probe`）
- [WebSocket 通信协议文档](docs/websocket_zh.md) - 主要用于开发与调试阶段的通信协议规范
- [MCP 协议物联网控制用法说明](docs/mcp-usage_zh.md) - 通过 MCP 协议控制物联网设备的用法与示例
- [MCP 协议交互流程](docs/mcp-protocol_zh.md) - 设备端 MCP 协议的消息结构与实现方式
- [动态文字字形推送协议扩展](docs/glyph-push_zh.md) - 服务端按需向设备下发缺失位图字形（`glyph_push`）
- [空闲态单向语音通知协议（英文）](docs/notify.md) - 设备空闲时下发单向语音播报与同步字幕（`notify`）
- [BluFi 蓝牙配网指南](docs/blufi_zh.md) - 基于 BLE 的 Wi-Fi 配网启用方式与工作流程
- [自定义资源分区说明（英文）](docs/custom-assets.md) - `assets` 分区布局及固件升级/合包烧录注意事项

## 浮光节令 HoloFest（微雪 2.16 寸 AMOLED）

> 把四季流转、全息时钟、窗外晴雨，和一位灵动陪聊的小智 AI 粒子桌宠，装进桌上的一方玻璃棱镜里。

把一块 **40mm 玻璃分光棱镜** 平放在 2.16 寸纯黑 AMOLED 屏幕上，就能在方寸之间看见满屏悬浮旋转的 3D 圣诞树、红灯笼、二十四节气、实时天气与精密全息时钟，搭配左右国风竖排楷体题字与朱砂印章；轻敲棱镜或轻点屏边，烟花就在指尖绽放，对着它轻轻吹口气，满屏星尘瞬间飞散再优雅重聚。

它同时还是一位**随时待命的小智 AI 语音伴侣 & 全息粒子桌宠**——喊一声「你好小智」，屏幕立刻亮出灵动眨眼的发光粒子双眼与动态声波嘴型，陪你自然聊天、查百科，也能一句话切节气、看天气、切时钟、换桌宠表情、放烟花或报出手机设置网址。

**浮光节令（HoloFest）** 基于开源项目 [小智（XiaoZhi）ESP32](https://github.com/78/xiaozhi-esp32) 二次开发，完整保留原有 AI 语音对话，面向 40mm 桌面分光棱镜打造了全套 3D 全息光影、全息星仪时钟、小智粒子桌宠、实时天气、三键实体操控与手机网页工坊。

<p align="center">
  <img src="docs/images/stage-christmas.png" width="180" alt="圣诞节全息圣诞树" />
  <img src="docs/images/stage-pet.png" width="180" alt="小智粒子桌宠" />
  <img src="docs/images/stage-clock.png" width="180" alt="全息星仪时钟" />
  <img src="docs/images/weather-thunder.png" width="180" alt="实时全息雷阵雨" />
</p>

- **适用开发板**：微雪 `Waveshare ESP32-S3-Touch-AMOLED-2.16`（480×480 AMOLED 触摸屏）
- **搭配棱镜**：40×40×40mm 50:50 玻璃分光棱镜（平放静置在屏幕上即可）
- **文档入口**：[功能介绍](docs/功能介绍.md) · [首次烧录与使用教程](docs/首次使用教程.md)

### 核心亮点

#### 小智 AI 粒子桌宠 & 语音对话记录

平时它可以是安静旋转的节气光影或时钟，也能常驻为纯黑极简的**全息粒子桌宠**——拥有 **10 种灵动全息表情**（待机灵眸、专注聆听、声波对话、开心笑眼、心动爱心、惊喜睁眼、好奇思考、委屈泪光、傲娇怒目、慵懒微眯），会自然眨眼、四处张望，每一种表情都有专属动态发光嘴型。

- **轻敲棱镜切表情**：在桌宠画面下轻敲棱镜顶面（或点按屏边），立刻顺次切换表情；连敲两下秒变心动爱心眼，吹气则惊喜睁眼并吹散像素；
- **语音对话自动联动**：喊一声「你好小智」（或单击 `BOOT` 键），自动唤出桌宠聆听/说话声波嘴型，全息界面保持纯净无杂乱字幕；长按 `BOOT` 键切入小智对话界面，还能清晰回看多轮聊天记录；
- **一句话直控全场**：
  - **换视图与轮播**：「切到全息时钟」「切到小智桌宠」「看看天气」「切回节气」「天气、时钟和节气每 30 秒轮播」
  - **换节日与节气**：「切到圣诞节」「看看冬至」「看看雨水」「切到自定义 1」「恢复自动历法」
  - **调天气与特效**：「把天气改成郑州」「看看下雪特效」「放个烟花」「恭喜发财」「打开镜像」「设置网址是多少」

<p align="center">
  <img src="docs/images/stage-pet.png" width="165" alt="小智待机灵眸" />
  <img src="docs/images/stage-pet-happy.png" width="165" alt="小智开心笑眼" />
  <img src="docs/images/stage-pet-loving.png" width="165" alt="小智心动爱心" />
  <img src="docs/images/stage-pet-speaking.png" width="165" alt="小智声波对话" />
  <img src="docs/images/stage-xiaozhi-chat.png" width="165" alt="小智多轮对话记录" />
</p>

#### 全息星仪时钟：精密双环表盘，居中纯粹耐看

专供桌面摆件设计的纯黑**全息星仪时钟**：双层蓝青精密表圈搭配 60 格清晰刻度与香槟金 12/3/6/9 主时标，外圈流淌丝滑扫秒彗星光弧，内环实时走动金色时针宝石与青色分针指针；表盘正中对称排布日期、立体发光大字时间与秒数，零干扰纯黑底色，支持独立常驻或与天气、节气、桌宠定时平滑轮播。

<p align="center">
  <img src="docs/images/stage-clock.png" width="230" alt="全息星仪时钟" />
</p>

#### 4 大节日 + 自定义纪念日，自带 4 秒开场光影

全息主景居中大比例铺满棱镜视野，左侧极细竖排霓虹时钟，右侧朱砂小印章与竖排楷体发光题字；每次切换主题先播一段 4 秒螺旋凝聚开场动画，边缘时间和文字支持在按键或手机后台随时选 **「常驻显示」「3 秒淡出」** 或 **「全部关闭（纯黑无字）」**。

<p align="center">
  <img src="docs/images/stage-christmas.png" width="180" alt="圣诞节" />
  <img src="docs/images/stage-spring-festival.png" width="180" alt="春节" />
  <img src="docs/images/stage-halloween.png" width="180" alt="万圣节" />
  <img src="docs/images/stage-mid-autumn.png" width="180" alt="中秋节" />
</p>

支持设置 1 个**自定义纪念日 / 生日**——当天自动亮起 3D 星光双层蛋糕，**对着棱镜轻轻吹口气就能吹灭蜡烛，升起青烟并炸开三连发金色烟花**。

<p align="center">
  <img src="docs/images/stage-birthday.png" width="210" alt="自定义纪念日星光蛋糕" />
</p>

#### 24 节气 · 24 套中国传统国风 3D 雕塑

开机联网后自动对照公历与农历，到了哪一天就亮起哪一天的节气或节日。全部 24 节气各有专属传统意象——立春春燕、雨水油纸伞、惊蛰雷鼓紫电、谷雨牡丹、芒种荷塘蜻蜓、夏至浑天仪、秋分银杏、霜降红枫、立冬围炉煮茶、大寒踏雪寻梅，陪你走过一整年。

<p align="center">
  <img src="docs/images/term-jingzhe.png" width="165" alt="惊蛰" />
  <img src="docs/images/term-chunfen.png" width="165" alt="春分" />
  <img src="docs/images/term-lixia.png" width="165" alt="芒种" />
  <img src="docs/images/term-xiazhi.png" width="165" alt="夏至" />
</p>
<p align="center">
  <img src="docs/images/term-bailu.png" width="165" alt="白露" />
  <img src="docs/images/term-shuangjiang.png" width="165" alt="霜降" />
  <img src="docs/images/term-daxue.png" width="165" alt="大雪" />
  <img src="docs/images/term-dongzhi.png" width="165" alt="大寒" />
</p>

#### 窗外晴雨搬进棱镜：实时全息天气

免注册、免填 Key，连上 Wi-Fi 自动按设定城市每 30 分钟静默刷新天气。晴日（发光日轮与 12 道渐变金芒）、晴夜（闭合弯月与闪烁伴星）、多云（立体积云配探头暖阳）、雨天（高悬雨云与立体斜雨涟漪）、雷阵雨（雷云与粗金闪电）、下雪（巨型六角旋转冰晶雪花）、雾风 **7 套 3D 天气形态鲜明、一目了然**。

支持固定单一视图或定时平滑轮播（节气/天气交替、三视图轮播、全视图轮播）；任意时刻在屏边**上下一滑**即可在「节气 → 天气 → 时钟 → 桌宠」间自由循环，天气下左右滑还能逐个预览全部特效。

<p align="center">
  <img src="docs/images/weather-sunny.png" width="155" alt="晴日" />
  <img src="docs/images/weather-night.png" width="155" alt="晴夜" />
  <img src="docs/images/weather-cloudy.png" width="155" alt="多云" />
  <img src="docs/images/weather-rain.png" width="155" alt="雨天" />
  <img src="docs/images/weather-thunder.png" width="155" alt="雷阵雨" />
  <img src="docs/images/weather-snow.png" width="155" alt="下雪" />
</p>

#### 三键全控 + 桌面零位移互动

玻璃棱镜平放静置在屏幕上，**完全不需要倾斜或摇晃机身**，机身顶部三枚实体按键与屏边手势即可轻松掌控：

| 实体按键（屏幕正面从左到右） | 单击 | 双击 | 长按 | 三击 |
| :--- | :--- | :--- | :--- | :--- |
| **左键 `KEY`** | 小智音量 `+10%` | 开关棱镜镜像 | 切换边缘文字（常驻/淡出/隐藏） | 循环切换四大视图 |
| **中键 `PWR`** | 小智音量 `-10%` | 切换边缘文字（常驻/淡出/隐藏） | 按约 1.2 秒开关棱镜镜像（长按 6 秒关机） | — |
| **右键 `BOOT`** | 唤醒 / 打断小智 | 循环切换下一主题 | 切全息舞台 / 小智对话界面 | 触发当前强彩蛋 |

- **轻敲与点屏边**：节气/天气下点屏边或轻敲棱镜，烟花/闪电原地炸开（连敲 2 下触发暴风雪或金币雨）；桌宠下轻敲一下直接切换小智表情；
- **对着棱镜吹口气**：闲置时轻吹一口气，3D 粒子瞬间飞散成满屏星尘再优雅聚回（生日蛋糕吹灭蜡烛，桌宠惊喜睁眼）；
- **手机网页控台 & 3D 工坊 DIY**：手机连同一 Wi-Fi 打开 **`http://holofest.local`**（或直接问小智“设置网址是多少”），无需装 App 即可调音量、棱镜镜像、亮度、显示模式、天气城市，也能在「浮光工坊」画霓虹涂鸦或把照片转为 3D 发光像素画存入 4 个掉电保存槽位。

<p align="center">
  <img src="docs/images/stage-diy-doodle.png" width="210" alt="DIY 霓虹手绘" />
  <img src="docs/images/stage-diy-pixel.png" width="210" alt="DIY 悬浮发光像素画" />
</p>

完整图文说明见 👉 [功能介绍](docs/功能介绍.md)。

### 烧录与第一次使用

仅适配微雪 **`Waveshare ESP32-S3-Touch-AMOLED-2.16`**，其他尺寸开发板不可通刷。

1. 用支持传数据的 Type-C 线把开发板连上电脑，用 Chrome / Edge 打开 [esptool-js 网页烧录工具](https://espressif.github.io/esptool-js/)（也支持用 `idf.py` 自行编译烧录）；
2. 首次刷机先点 `Erase Flash`，再将合并固件写入 `0x0`，重启开机；
3. 手机连上 `Xiaozhi-XXXX` 热点配好 2.4GHz Wi-Fi，去 [xiaozhi.me](https://xiaozhi.me) 填屏幕 6 位码绑定小智账号；
4. 平稳放上 40mm 玻璃分光棱镜，双击左键 `KEY`（或长按中键 `PWR` 1.2 秒）一键调正棱镜镜像，喊一声 **「你好小智」** 即可开玩。

本仓库自行编译（需 ESP-IDF 6.x）：`python scripts/build.py waveshare/esp32-s3-touch-amoled-2.16`

零基础一步步图文步骤看 👉 [首次烧录与使用教程](docs/首次使用教程.md)。

本节功能移植自 [happydamon/holofest-ai-prism](https://github.com/happydamon/holofest-ai-prism)（v1.0.3，MIT 许可证），社区二次开发，非小智官方功能。

## 大模型配置

如果你已经拥有一个小智 AI 聊天机器人设备，并且已接入官方服务器，可以登录 [xiaozhi.me](https://xiaozhi.me) 控制台进行配置。

👉 [后台操作视频教程（旧版界面）](https://www.bilibili.com/video/BV1jUCUY2EKM/)

## 相关开源项目

在个人电脑上部署服务器，可以参考以下第三方开源的项目：

以下项目由社区开发者独立维护，仅供学习交流使用。

- [xinnan-tech/xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server) Python 服务器
- [joey-zhou/xiaozhi-esp32-server-java](https://github.com/joey-zhou/xiaozhi-esp32-server-java) Java 服务器
- [AnimeAIChat/xiaozhi-server-go](https://github.com/AnimeAIChat/xiaozhi-server-go) Golang 服务器
- [hackers365/xiaozhi-esp32-server-golang](https://github.com/hackers365/xiaozhi-esp32-server-golang) Golang 服务器

使用小智通信协议的其他平台客户端项目：

- [huangjunsen0406/py-xiaozhi](https://github.com/huangjunsen0406/py-xiaozhi) Python 客户端
- [TOM88812/xiaozhi-android-client](https://github.com/TOM88812/xiaozhi-android-client) Android 客户端
- [100askTeam/xiaozhi-linux](https://github.com/100askTeam/xiaozhi-linux) 百问科技提供的 Linux 客户端
- [78/xiaozhi-sf32](https://github.com/78/xiaozhi-sf32) 思澈科技的蓝牙芯片固件
- [QuecPython/solution-xiaozhiAI](https://github.com/QuecPython/solution-xiaozhiAI) 移远提供的 QuecPython 固件

官方配套文档与自定义资源工具：

- [78/xiaozhi-docs](https://github.com/78/xiaozhi-docs) 官方教程与文档站点（[docs.xiaozhi.me](https://docs.xiaozhi.me/zh/)）源码仓库
- [78/xiaozhi-assets-generator](https://github.com/78/xiaozhi-assets-generator) 自定义资源生成器（唤醒词、字体、表情、背景）

## 关于项目

这是一个由虾哥开源的 ESP32 项目，以 MIT 许可证发布，允许任何人免费使用，修改或用于商业用途。

我们希望通过这个项目，能够帮助大家了解 AI 硬件开发，将当下飞速发展的大语言模型应用到实际的硬件设备中。

如果你有任何想法或建议，请随时提出 Issues 或加入 [Discord](https://discord.gg/C759fGMBcZ) 或 QQ 群：1139262059

## Star History

如果小智对你有帮助，欢迎点页面右上角的 Star。

<a href="https://star-history.com/#78/xiaozhi-esp32&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=78/xiaozhi-esp32&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=78/xiaozhi-esp32&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=78/xiaozhi-esp32&type=Date" />
 </picture>
</a>
