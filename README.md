# LoveRecipes (爱意食谱) 🍳

[![Mpx](https://img.shields.io/badge/Framework-Mpx-brightgreen.svg)](https://mpxjs.cn/)
[![Vue3](https://img.shields.io/badge/Vue-3.x-blue.svg)](https://vuejs.org/)
[![AI-Powered](https://img.shields.io/badge/AI-GPT--4o--Vision-orange.svg)](https://openai.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **让“今晚吃什么”不再是情侣间的终极送命题。**
> 这是一个基于 AI 视觉识别的情侣互动生活 SaaS 小程序，通过扫描冰箱残余食材，自动化生成恋爱中的烹饪决策。

[📺 查看 Demo 演示 (Placeholder)](#) | [🚀 快速开始](#quick-start) | [🛠 商业化路线图](#roadmap)

---

## 🌟 核心亮点 (Core Features)

### 1. AI 冰箱扫描仪 (AI Fridge Vision)
*   **多模态识别**：上传冰箱照片，利用 GPT-4o Vision 自动识别剩余食材清单。
*   **情感化推荐**：AI 厨神根据食材现状，以“风趣/调侃”的口吻推荐最适合情侣互动的菜谱。

### 2. 异步点菜协议 (Asynchronous Ordering)
*   **角色绑定**：独创“Room-based”情侣绑定机制，支持点菜端（女王）与执行端（煮夫）身份实时流转。
*   **订阅推送**：基于微信订阅消息，点菜瞬间即刻触达男方手机。

### 3. 傻瓜式烹饪引导 (Step-by-Step Guide)
*   **交互式步骤**：支持 Checkbox 备菜模式与横向 Swiper 步骤拆解。
*   **内置计时器**：针对复杂烹饪环节，提供一键计时功能。

---

## 🛠 技术架构 (Tech Stack)

*   **前端框架**: [Mpx Framework](https://mpxjs.cn/) + **Vue 3 Composition API**
*   **后端支撑**: **微信云开发 (CloudBase)** (Serverless 架构)
*   **AI 引擎**: OpenAI GPT-4o-Vision / Gemini 1.5 Pro API
*   **样式方案**: SCSS + 奶油质感 UI 规范 + Glassmorphism (毛玻璃) 动效

---

## 📁 目录结构 (Directory Structure)

```text
├── cloudfunctions/             # 云函数 (Node.js)
│   ├── auth/                   # 账户绑定与鉴权
│   └── recognizeAndRecommend/  # AI 视觉处理与菜谱分发
├── src/
│   ├── pages/
│   │   ├── index.mpx           # 首页：点菜瀑布流
│   │   ├── fridge.mpx          # AI 扫描页
│   │   └── detail.mpx          # 烹饪指南页
│   ├── components/             # 复用组件库
│   ├── store/                  # Pinia/Vuex 状态管理
│   └── app.mpx                 # 小程序入口
└── mpx.config.js               # Mpx 配置文件
```

---
