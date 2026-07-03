# CQ火腿练习场

> 面向业余无线电爱好者的沉浸式学习平台 — 从持证到敢开机，零风险练习

## 项目概述

CQ火腿练习场是一个纯前端单页应用（SPA），帮助业余无线电爱好者完成从理论学习到实际操作的全流程练习。项目无需后端服务器，所有数据存储在浏览器 localStorage 中，可静态部署到任意 HTTP 服务器或直接本地打开。

## 核心功能

### 1. 理论学习模块
- **题库刷题**：A/B/C 三类操作证考试真题共 3108 题，支持顺序/随机/知识点筛选，即时判分
  - A 类：683 题（入门操作证）
  - B 类：1143 题（中级操作证）
  - C 类：1282 题（高级操作证）
- **级别切换**：在理论学习页面顶部一键切换 A/B/C 类别，题库即时加载
- **错题本**：自动收集错题，支持针对性复习和掌握标记
- **模拟考试**：30 题随机组卷，60 分及格，成绩可记入排行榜
- **法规摘要**：频率分配、功率限制、操作规范等核心法规速查
- **名词解释**：HAM 常用术语可搜索词典
- **摩斯电码**：字母/数字对照表 + 音频播放练习

### 2. 虚拟电台模块
- **写实手持电台模拟器**：
  - 分段式可拉伸/缩回天线（拖拽天线顶端球体交互）
  - 旋钮两侧频率调节按键（与下方功能按键尺寸一致）
  - 固定参考指针标记旋钮旋转位置
  - 天线底座连接件与机身自然衔接
  - 开关机屏幕尺寸一致（所有元素保持占位）
  - 开机触发旋钮中心绿色波纹，PTT 触发红色波纹
- **频率调节**：旋钮拖拽调频 + 左右按键微调，支持 VFO/信道模式切换
- **A/B/C 等级切换**：三类级别自由切换，题库与电台联动
- **PTT 发射**：按住 PTT 发射（含发射音效），实时频率合规检查
- **Web Audio API 合成音效**：按键音、开机音、发射白噪声、告警音等全部代码合成
- **VU 音量表**：PTT 发射时实时动态显示
- **S 表**：信号强度指示，带动画摆动
- **操作日志**：记录所有操作行为和频率变更

### 3. 通联模拟模块
- **3 个递进场景**：
  - 初级：基础通联（普通话，CQ→回应→信号报告→73）
  - 中级：Q简语通联
  - 高级：全简语通联
- **PTT 状态机**：`idle → tx → rx → idle → done` 完整通联时序
- **TTS 语音合成**：SpeechSynthesisUtterance 模拟对方电台语音
- **打断检测**：对方说话时按 PTT 会中断通联，扣 20 分
- **100 分制打分**：含扣分明细、完整通联记录、成绩持久化
- **键盘空格键**：支持空格键代替 PTT 操作

### 4. 排行榜模块
- **本周/本月**：模拟考试成绩排行（可留昵称上榜）
- **通联记录**：QSO 练习历史，含总次数/最高分/平均分统计

### 5. UI 设计
- **Lucide Icons 图标系统**：全站使用轻量级扁平 SVG 图标，无 emoji
- **CSS 变量主题系统**：统一的尺寸/颜色/发光工具类
- **深色科技风**：CRT 扫描线背景、瀑布图频谱、水波纹信号动画
- **响应式布局**：适配桌面和移动端

## 技术架构

### 技术栈
| 项目 | 选型 |
|------|------|
| 架构 | 纯前端 SPA，单 HTML 文件 |
| 框架 | 无框架，原生 JavaScript + 模块模式 |
| 路由 | Hash 路由（`#/`, `#/theory`, `#/radio`, `#/qso`, `#/leaderboard`） |
| 数据存储 | localStorage（匿名用户进度） |
| 音频 | Web Audio API（合成音效）+ SpeechSynthesisUtterance（TTS） |
| 题库 | 静态 JSON 文件（A 类 683 题 / B 类 1143 题 / C 类 1282 题） |
| 图标 | Lucide Icons（CDN 引入，扁平 SVG） |
| 样式 | 内联 CSS，CSS 变量主题系统 |
| 字体 | 系统字体 + 自定义 Web Font（_shared/fonts/） |

### JS 模块结构
```
App          — 路由、导航、全局UI（toast/modal/guide）、题库加载与级别切换
Store        — localStorage CRUD（进度/错题/考试/排行榜/QSO记录/昵称）
TheoryModule — 题库刷题/错题本/模拟考试/法规/名词/摩斯码/级别切换UI
RadioModule  — 虚拟电台模拟（频率/旋钮/按键/天线拖拽/PTT/音效/频段权限）
FXModule     — 视觉特效（波纹/瀑布图/开机序列/频扫/发射光晕）
Icons        — Lucide 图标工具类
QsoModule    — 通联模拟（场景/PTT状态机/TTS/打分/结果）
LeaderboardModule — 排行榜（考试排行/通联记录）
```

### 主题设计
- 深色科技风：`#0A0E1A` 背景
- 信号绿：`#00FF88`（主强调色）
- 电波蓝：`#00D4FF`（次强调色）
- 琥珀色：`#FFB800`（警告/等待状态）
- 等宽字体用于频率/呼号等技术信息显示

## 文件结构

```
cq-ham-practice/
├── index.html              # 主应用（含全部HTML/CSS/JS）
├── assets/
│   ├── questions-a.json    # A类题库（683题）
│   ├── questions-b.json    # B类题库（1143题）
│   └── questions-c.json    # C类题库（1282题）
├── _shared/
│   └── fonts/              # 自定义Web字体
│       ├── DMMono-Regular.ttf
│       ├── Outfit-Bold.ttf
│       ├── Outfit-Regular.ttf
│       ├── WorkSans-Bold.ttf
│       └── WorkSans-Regular.ttf
└── cq-ham-practice.html    # 报名展示页（独立页面）

cq-ham-prd/
├── cq-ham-prd.html         # PRD产品需求文档
├── _shared/
│   ├── fonts/              # 同上字体
│   └── js/
│       └── mermaid.min.js  # Mermaid图表库
```

## 本地运行

### 方式一：Python 内置服务器（推荐）
```bash
cd cq-ham-practice
python3 -m http.server 8080
# 浏览器打开 http://localhost:8080/
```

### 方式二：Node.js
```bash
cd cq-ham-practice
npx serve -p 8080
# 或 npx http-server -p 8080
```

### 方式三：VS Code Live Server
安装 Live Server 插件，右键 `index.html` → Open with Live Server

### 注意事项
题库 JSON 通过 fetch 加载，必须通过 HTTP(S) 协议访问，不能用 `file://` 协议直接打开。

## 部署上线

本项目为纯静态文件，可部署到任意静态托管平台：
- **GitHub Pages**：上传 `cq-ham-practice/` 目录到仓库，启用 Pages
- **Netlify / Vercel**：拖拽 `cq-ham-practice/` 目录即可部署
- **Nginx**：将 `cq-ham-practice/` 目录放入 `/usr/share/nginx/html/`

## 开发指南

### 题库 JSON 格式
```json
{
  "version": "v2024.03",
  "category": "A",
  "total": 683,
  "questions": [
    {
      "id": "MC2-0001",
      "ref": "LY0001",
      "knowledge_point": "1.1.1",
      "question": "题干文本",
      "options": ["选项A", "选项B", "选项C", "选项D"],
      "correct_answer": [0, 2],
      "is_multi": true
    }
  ]
}
```
应用启动时自动并行加载 `questions-a.json`、`questions-b.json`、`questions-c.json`，无需手动修改 fetch 路径。

### 添加新通联场景
在 `QsoModule.scenarios` 数组中添加新场景对象：
```javascript
{
  id: 'custom',
  title: '自定义场景',
  diff: '中级',
  desc: '场景描述',
  steps: [
    { type: 'user', action: 'CQ呼叫', prompt: '提示文字',
      userText: '通联记录显示文本', speakText: 'TTS播报文本' },
    { type: 'other', text: '对方回应显示文本', speakText: 'TTS播报文本' },
  ]
}
```

### 修改主题色
编辑 `index.html` 顶部 `:root` CSS 变量：
```css
:root {
  --bg: #0A0E1A;        /* 主背景色 */
  --accent: #00FF88;     /* 信号绿（主强调色） */
  --accent2: #00D4FF;    /* 电波蓝（次强调色） */
}
```

### 修改频率权限规则
编辑 `RadioModule.levelAccess` 和 `RadioModule.allBands` 数组，按 `[min_mhz, max_mhz, band_name, is_amateur]` 格式添加。

## 浏览器兼容性

| 浏览器 | 支持情况 |
|--------|---------|
| Chrome 90+ | 完全支持 |
| Edge 90+ | 完全支持 |
| Safari 14+ | 完全支持 |
| Firefox 88+ | 完全支持 |
| 移动端 Chrome/Safari | 支持响应式布局 |

## 项目数据

- 主应用代码：4268 行（单文件）
- 题库总量：3108 题（A 类 683 + B 类 1143 + C 类 1282）
- 通联场景：3 个（初级/中级/高级）
- 音频：全部代码合成（无外部音频文件）
- 图标：Lucide Icons（CDN）
- 总大小：约 1.8MB

## 版本历史

- **v1.1** — 2026-07-03
  - 新增 B 类（1143 题）和 C 类（1282 题）题库
  - 理论学习模块增加 A/B/C 级别切换入口
  - 电台级别选择与题库联动
  - 全站 emoji 替换为 Lucide Icons 图标系统
  - 天线改为分段式可拉伸写实风格，支持拖拽交互
  - 旋钮增加频率调节按键（与功能按键尺寸一致）
  - 固定参考指针标记旋钮旋转位置
  - 信号波纹中心改为旋钮位置，置于底层
  - 开关机屏幕尺寸保持一致
  - 首页卡片移除装饰渐变覆盖层
- **v1.0** — 2026-07-03
  - 完成全部 4 步开发：理论模块、虚拟电台、通联模拟、打磨收尾
  - 深色科技风主题
  - 移动端响应式适配
  - QSO 成绩记录与排行榜
