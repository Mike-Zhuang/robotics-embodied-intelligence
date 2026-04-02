# Mind-Matter: 机器人与具身智能在未来课堂的应用
# Mind-Matter: Embodied Swarm Intelligence for Future Classroom

> 同济大学“机器人与具身智能”课程作业一 | Tongji University Robotics and Embodied Intelligence Coursework

<div align="center">

![Unity](https://img.shields.io/badge/Unity-6000.3.1f1-black?logo=unity)
![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![MediaPipe](https://img.shields.io/badge/AI-MediaPipe-orange)
![ZhipuAI](https://img.shields.io/badge/LLM-GLM--4V-purple)
![License](https://img.shields.io/badge/License-Apache_2.0-green)

[演示视频] | [项目文档] | [English Version]

**"Knowledge should be tangible." (知识应当是可触摸的)**

</div>

---

## 📖 项目背景与立项依据 (Background)

**Mind-Matter** 是一个面向 2035 年未来课堂的智能教育机器人系统，由同济大学**《机器人与具身智能》**课程要求孵化。该项目旨在探索如何利用“视觉感知 + 群体机器人 + 人工智能”的组合，让抽象知识以物理形态呈现在学生面前。

正如《中国教育现代化 2035》强调了智能化校园建设，本项目致力于解决当前智慧教室中**“维度缺失”、“交互被动”与“情感断联”**三大痛点，让学生不再只是“看屏幕的人”，而是“操纵知识的人”。本系统突破传统的图形用户界面（GUI），提出了**具身认知 (Embodied Cognition)**的交互范式，将教育机器人的应用从单纯的“电子助教屏幕”升级为“覆盖桌面的交互空间”。

## ✨ 核心特性 (Key Features)

系统利用计算机视觉捕捉学生的情绪、视线与手势，通过 **UDP 协议** 实时驱动桌面上的纳米群体机器人（Swarm Robotics）进行物理重构。无论是地理课的山川隆起，还是物理课的引力塌陷，都能通过 **流体动力学仿真** 与 **多模态 AI**让知识实体化。

### 🧠 感知认知层 (The Brain - Python)
* **多模态情感计算**: 实时分析面部微表情（困惑皱眉、兴奋微笑、疲劳眨眼），量化学习者的真实认知状态。
* **具身手势交互 (God's Hand)**:
    * **双极力场**: 左手造山（物理隆起），右手造海（引力塌陷）。
    * **上帝视角**: 支持双指尖实时 3D 坐标映射以完成机器人调控。
* **AI视觉语义理解**: 结合 **大语言模型 (GLM-4V)**，通过识别镜头前的书本教材，自动切换专属学科场景（如理科课本触发“物理引力底盘”）。

### 🌊 表现控制层 (The Body - Unity)
* **实时桌面物理重构 (Shallow Water Simulation)**: 基于波动物理方程还原桌面级的流体力学模拟，支持阻尼衰减反馈。
* **动态机器人集群调度**: 结合纳米机器人阵列算法，实现障碍规避、聚合与形态变化控制。
* **多尺度渲染展现**: 学科模式下可按参数自动呈现等高线地形与空间变换。
* **混合接管控制**: 支持 "AI 自主情绪感知介入" 与 "手动强制控制" 的双模式切换。

---

## 🛠️ 安装指南 (Installation)

### 前置要求
* **设备**: 能捕捉上身面部与手部动作的摄像头（建议 720p 以上）。
* **API**: 需申请并获取智谱 AI 的 API Key。

### 1. Python 端环境配置

建议使用 conda 构建环境：

```bash
# 1. 创建并激活环境
conda create -n robotics_env python=3.10
conda activate robotics_env

# 2. 安装依赖包
pip install -r requirements.txt
```

### 🔐 环境安全配置

请勿硬编码 API 凭证。在本地执行以下操作导入秘钥：

```bash
export ZHIPU_API_KEY="your_api_key_here"
```

（`mind_reader.py` 内部已设为安全读取该环境变量以对接服务）

### 2. Unity 端环境配置

* **引擎要求**: Unity 6000.3.1f1 
* **导入流程**:
    1. 在 Unity Hub 点击 **Add**，选中 `FutureClassroom` 目录。
    2. 等待资源装载渲染初始化。
    3. 双击 `Assets/Scenes/SampleScene` 验证场景。

---

## 🎮 使用手册 (User Manual)

### 🚀 快速启动
1. 在 Unity 编辑器按下 **Play** 开始仿真呈现台。
2. 命令行执行：`python mind_reader.py` 唤起前置特征抓取。
3. 对着摄像头保持自然，同时按键 **C** 进行个人的生物数据校准。

### 🎹 交互指令 (Controls)

| 键盘按键 | 操作功能 | 说明 |
| :--- | :--- | :--- |
| **C** | Calibrate (面部标定) | 重置面部特征计算的初始参考值，首次启动必按。 |
| **B** | Book Scan (物体感知) | 举出教材或教具按下 B，调用 AI 解析并重构空间特征场景。 |
| **H** | Hand Toggle (空间跟踪) | 开启手部姿态识别系统。 |
| **左手移动** | 正向干预 (造山) | 指挥受控机器集群聚集隆起。 |
| **右手移动** | 逆向干预 (造海/低谷) | 指挥集群发散产生空间陷落。 |

### 🌍 课程场景映射 (Subject Modes)
* **⚛️ 物理探索 (Physics)**: 模拟时空引力场 (Gravity Wells)，直观学习场力衰减与质量坍缩。
* **🌍 地貌演化 (Geography)**: 分级设色仿真 (Hypsometric Tinting)，实时生成山脉积雪。
* **📐 数学几何 (Math)**: 可视化重塑复杂的曲面结构（如鞍面、高斯曲率演示）。
* **🏛️ 历史文脉 (History)**: 生成代表历史纪元的阵列浮动块矩阵。

### 🎭 无感环境交互 (Emotional Feedback)
* **😐 Normal (专注/静默)**: 处于待命的宁静镜面状态等待输入。色彩：**科技蓝**。
* **😁 Happy (积极亢奋)**: 映射轻盈灵动的动态波浪节奏。色彩：**生机绿**。
* **🤔 Confused (思维阻滞)**: 主动为当前学科提供三维解析辅助底盘，协助攻克难点。色彩：**深邃黑**。
* **😴 Sleepy (脑力疲乏)**: 降频转化为缓慢升降的整体正弦浮波给与视觉舒缓调节。色彩：**警示橙**。

---

## 🤝 软硬件架构设计 (System Architecture)

```mermaid
graph TD
    A[摄像头流输入] --> B(Python: MediaPipe 姿态引擎)
    B --> C{认知决策处理中心}
    C -- 情感微表情特征 --> D[认知状态量化与判定]
    C -- 手指3D坐标 --> E[实体空间干预计算]
    C -- 图像抽帧 + B键 --> F[智谱 GLM-4V 视觉大模型语义辨别]
    
    D & E & F --> G[UDP 同步传输隧道]
    
    G -- 联合JSON指令集 --> H[Unity: SwarmController 集群调控器]
    
    H --> I["基础物理引擎 (流动控制)"]
    H --> J[纳米机器人自适应集群调度]
    I & J --> K[立体课堂全息物理桌面]
```

## 📄 版权说明 (License)

本项目采用 Apache 2.0 许可证。
This project is licensed under the Apache License 2.0.

Author: Mike @ Tongji University
