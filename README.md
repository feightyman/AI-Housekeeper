# 🤖 AI Smart Housekeeper (AI 智能管家)

   

本项目基于**虾哥（geekxingyun）开源的小智（XiaoZhi）AI 语音助手项目**进行深度二次开发与扩展。
在保留原项目优秀的大模型语音交互交互、VAD 语音活动检测、流式音频收发能力的基础上，本作引入了**异构双 MCU 架构（ESP32-S3 + ESP32）**，通过云端大模型意图识别（Function Calling）结合本地串口通信，实现了极其丰富的物理世界硬件联动。

本项目不仅是一套代码，更是完整的硬件终端，配套了基于**嘉立创 EDA** 自主设计的专属 PCB，以及结构适配的 3D 打印外壳，打造了一款名副其实的“全能桌面 AI 管家”。
![2ae84cc7188664f1ab0fc7003a46283f](https://github.com/user-attachments/assets/6a57bfae-2765-47f6-ac67-2dc18c93704e)
![332f79844998897f2c75d442b685c06c](https://github.com/user-attachments/assets/ef33aabd-d27a-46d7-b1f8-e903a47b9d55)
![3bcac78454b8e6f80b7381aacdc42d25](https://github.com/user-attachments/assets/52505e46-121c-4890-9890-f8b949d21700)
![a64fd4e7b738c3b4be5edd27c610198c](https://github.com/user-attachments/assets/19f3f629-d57f-4c7c-8c10-04219dda4040)
![fe85a9ed08ea884bdfd0359957ccb55d](https://github.com/user-attachments/assets/7f5227ff-929e-45e6-bc2f-2cde2c43f17c)
![3766340c423a3b1d968504d18b863a6d](https://github.com/user-attachments/assets/cd796d2d-ca51-4d8b-9887-53183c126397)
![758e195f0f7d32619333328f82ef429f](https://github.com/user-attachments/assets/ab754f8c-8ba5-4533-87b0-cd0add922302)
-----

## ✨ 核心亮点 (Key Features)

  * 🎙️ **自然语言连续对话**：基于小智 Bot 核心架构，支持全双工语音交互、唤醒词打断、极低延迟的流式语音识别（ASR）与语音合成（TTS）。
  * 🧠 **大模型意图解析 (Function Calling)**：大语言模型不仅能“聊天”，更能准确理解硬件控制指令（如：“把灯带调成浪漫的紫色”、“风扇开到最大”）。
  * 🔗 **主从双 MCU 异步架构**：ESP32-S3 专职负责高负载的 Wi-Fi、SSL 加密、音频编解码（I2S）；副控 ESP32 专职负责严苛时序的硬件驱动，彻底杜绝音频卡顿。
  * 💡 **WS2812 幻彩灯带与红外控制**：深度利用 ESP32 的 RMT（红外遥控）外设，精准输出时序，实现复杂的 WS2812 流水、呼吸、音乐律动等灯光特效。
  * ⚙️ **无级电机调速**：利用硬件 PWM 外设，解析云端下发的百分比数值，实现风扇/电机的顺滑调速。
  * 🛠️ **全套自研硬件**：结合嘉立创高品质 PCB 打样与 3D 打印光固化外壳，集成音频 Codec (如 ES8311)、扬声器腔体与拾音麦克风阵列。

-----

## 🛠️ 技术实现深度剖析 (Technical Details)

本项目的最大难点与创新点在于：**如何将云端大模型的“抽象语义”，稳定、实时地转化为物理硬件的“具体电平变化”**。

### 1\. 系统总体架构 (System Architecture)

系统采用 **“端-云-端” + “主从双控”** 架构：

1.  **感知与采集 (ESP32-S3)**：通过 I2S 接口从硅麦（MEMS Microphone）读取音频 PCM 数据。
2.  **前端信号处理**：在 S3 本地运行 VAD（语音活动检测）过滤静音，并将有效音频利用 Opus 高效压缩。
3.  **云端处理 (WebSocket)**：压缩后的音频通过 WebSocket 流式传输至云端（大模型+语音服务）。云端大模型提取出用户的“控制意图”（如 `Action: Set_LED, Color: #800080`），并通过 JSON 格式下发至 S3。
4.  **主从通信 (UART)**：S3 解析 JSON 后，提取出纯指令，通过板载的高速硬件串口（Hardware UART）打包发送给副控 ESP32。
5.  **硬件执行 (ESP32)**：副控 ESP32 处于随时监听状态，一旦接收到指令帧，立即调度底层的 PWM、RMT 外设进行硬件状态翻转。

### 2\. 主控 ESP32-S3：本地 GPIO 与状态机控制

在 S3 端，除了音频与网络，还负责最基础的 UI 交互与状态指示。

  * **状态机驱动 (State Machine)**：系统划分为 `WAITING`, `LISTENING`, `THINKING`, `SPEAKING` 等状态。
  * **本地 GPIO 控制**：直接调用 `driver/gpio.h`，在特定的状态下翻转 S3 自身的 GPIO（如点亮面板上的状态指示 LED），为用户提供即时的视觉反馈（无需等待网络延迟）。代码见 `main/led/` 模块的实现，利用了非阻塞的软件定时器控制闪烁频率。

### 3\. 主从 MCU 串口通信协议 (Inter-MCU Serial Protocol)

为了保证指令不丢包、不串位，S3 与 ESP32 之间制定了自定义的轻量级帧协议：

  * **物理层**：波特率 115200 或更高，8 位数据，无校验，1 位停止位。
  * **数据链路层 (帧结构)**：`[包头 0xAA 0x55] + [设备ID] + [指令类型] + [数据长度] + [有效载荷 Payload] + [CRC校验] + [包尾 0x0A]`。
  * **解析逻辑**：副控 ESP32 使用环形缓冲区（RingBuffer）与状态机接收串口数据。即使在处理复杂的电机 PWM 变化时，也不会因为中断阻塞而遗漏 S3 发来的灯带颜色改变指令。

### 4\. 副控 ESP32：硬件外设的硬核驱动

这是本项目“智控”的核心落地层：

  * **RMT 外设驱动 WS2812 (与红外发送)**
      * **原理**：WS2812 是一种对时序要求极高（纳秒级）的单总线 LED。传统的 GPIO 翻转由于 RTOS 的任务调度极易被打断导致颜色乱码。
      * **实现**：巧妙利用 ESP32 特有的 **RMT (Remote Control)** 外设。RMT 本是为了发送红外（IR）信号设计的，它可以将一段内存中的数据转化为精确脉冲宽度的波形输出。程序将大模型解析出的 RGB 值转换为 RMT 数据项（Items），由硬件 DMA 自动推送到总线，实现了 **CPU 零占用** 的全彩灯光效果渲染。
      * **红外拓展**：利用相同的 RMT 外设，还可以加载 NEC 协议库，直接向传统家电（空调、电视）发送红外控制波形。
  * **LEDC/MCPWM 外设驱动电机**
      * **原理**：直流电机的转速由 PWM 的占空比决定。
      * **实现**：接收到类似于 `{"motor_speed": 75}` 的指令后，ESP32 调用 `ledc_set_duty()` 函数。为避免电机启动瞬间电流过大导致电压拉低（甚至引发 MCU 重启），在代码中加入了**软件平滑斜坡算法（Ramping）**，使 PWM 占空比在几百毫秒内逐步上升至目标值，实现顺滑启动。

### 5\. 硬件工程与结构设计 (Hardware & Mechanical Design)

  * **PCB 设计 (嘉立创 EDA)**：主板充分考虑了音频的 EMC 走线，模拟地与数字地合理分割，保障了扬声器的高音质输出与麦克风的清晰拾音。主控与副控之间的 UART 走线加入了串联电阻以匹配阻抗并保护 IO。
  * **3D 打印外壳**：采用光固化/FDM 打印，内部设计了专门的**音腔结构（Acoustic Chamber）**。通过物理隔离麦克风与扬声器腔体，极大地降低了结构回声，提升了 AEC（声学回声消除）算法的实际表现，使得设备在自身播放音乐时依然能被轻易唤醒。

-----

## 📂 源码目录结构 (Directory Structure)

```text
AI-Housekeeper/
├── CMakeLists.txt
├── main/
│   ├── application.cc / .h      # 核心应用层，状态机与主控逻辑
│   ├── main.cc                  # ESP-IDF 入口 app_main
│   ├── audio_codecs/            # 音频编解码芯片驱动 (ES8311, ES8388 等)
│   ├── audio_processing/        # 唤醒词唤醒 (Wake word), AEC 等音频算法
│   ├── boards/                  # 各种硬件开发板的引脚配置与初始化
│   ├── display/                 # LCD/OLED UI 屏幕显示驱动层
│   ├── iot/                     # 本地设备物联层 (解析意图并分发控制)
│   │   ├── things/              # 具体的硬件抽象类 (Lamp, Motor, Screen...)
│   │   └── thing_manager.cc     # 物联设备注册与管理中心
│   ├── led/                     # S3 本地 GPIO 与状态指示灯控制
│   └── protocols/               # 与后端服务器通信的网络协议 (WebSocket, MQTT)
├── components/                  # (通过 idf_component.yml 自动拉取的依赖库)
├── scripts/                     # 音频格式转换与烧录脚本
└── docs/                        # 说明文档与硬件外壳接线图
```

*(注：副控 ESP32 的固件代码可能位于独立的分支、子模块或文件夹中，视您的实际代码组织方式而定。)*

-----

## 🚀 编译与烧录 (Build & Flash)

### 1\. 环境准备

本项目基于 [ESP-IDF v5.x](https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32s3/get-started/index.html) 开发。请确保已正确安装并配置好 IDF 环境变量（`get_idf`）。

### 2\. 获取源码

```bash
git clone https://github.com/yourusername/ai-housekeeper.git
cd ai-housekeeper
```

### 3\. 配置项目 (Menuconfig)

```bash
idf.py menuconfig
```

在菜单中配置：

  * **Wi-Fi SSID & Password**
  * **XiaoZhi Backend Server URL / WebSocket 接口**
  * 选择对应的 Board 配置文件（如果您使用的是自定义 PCB，请参考 `main/boards/` 目录添加您的针脚定义）。

### 4\. 编译与烧录

通过 USB 连接 ESP32-S3：

```bash
idf.py build
idf.py -p (PORT) flash monitor
```

*(例如：`idf.py -p COM3 flash monitor` 或 `idf.py -p /dev/ttyUSB0 flash monitor`)*

-----

## 🤝 致谢 (Acknowledgments)

  * **[geekxingyun (虾哥)](https://github.com/geekxingyun)**：致敬伟大的开源精神！本项目基于 [xiaozhi-esp32](https://www.google.com/search?q=https://github.com/xiao-zhi/xiaozhi-esp32) 衍生开发，感谢虾哥提供的高效稳定的端云交互底座。
  * **[JLCPCB (嘉立创)](https://www.jlcpcb.com/)**：感谢嘉立创提供的高效、高质量的 PCB 打样与 SMT 贴片服务。

-----

## 📜 许可证 (License)

本项目基于 [MIT License](https://www.google.com/search?q=LICENSE) 开源。欢迎任何人进行二次开发、分享与交流。如果您觉得本项目对您有帮助，欢迎点击右上角的 Star ⭐️！
