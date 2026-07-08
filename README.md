<p align="center">
  <strong>CQ火腿练习场</strong><br>
  面向业余无线电爱好者的沉浸式学习平台<br>
  理论刷题 · 虚拟电台 · 通联模拟 · 摩斯电码
</p>

<p align="center">
  <img src="https://img.shields.io/badge/题库-3108题-A类683+%7C+B类1143+%7C+C类1282-green?style=flat-square" alt="题库">
  <img src="https://img.shields.io/badge/纯前端-零依赖-orange?style=flat-square" alt="纯前端">
  <img src="https://img.shields.io/badge/单文件-可离线运行-blue?style=flat-square" alt="单文件">
  <img src="https://img.shields.io/badge/license-MIT-informational?style=flat-square" alt="License">
</p>

---

## 功能亮点

### 理论刷题
- **A/B/C 三类完整题库**（共 3108 题），覆盖入门到高级操作证考试
- 按知识点筛选 / 顺序或随机模式 / 即时判分
- **模拟考试**：30 题随机组卷，可选倒计时（无限制 / 20~90 分钟），成绩记入排行榜
- **错题本**：自动收录错题，支持「再做一次」重练和已掌握标记
- 法规速查 + 术语词典

### 虚拟电台
- 写实手持电台 UI：旋钮调频、PTT 发射、VU/S 表动态指示
- 分段式可拖拽天线、频率合规检查、A/B/C 等级切换
- 全部音效由 Web Audio API 实时合成，无需音频文件

### 通联模拟
- 3 个递进场景（基础通联 → Q 简语 → 全简语）
- PTT 状态机 + TTS 语音模拟 + 打断检测 + 100 分制评分

### 摩斯电码
- 字符对照表 + WPM 可调音频播放 + 限时挑战竞技
- 模拟电报输入：空格键 / 虚拟按键发码，实时解码

## 快速开始

**本地运行（需 HTTP 服务器）：**

```bash
cd cq-ham-practice
python3 -m http.server 8080
# 打开 http://localhost:8080/
```

**离线运行（单文件版）：**

直接打开根目录 `CQ-HAM-Practice.html`，无需网络，所有资源已内联。

## 技术栈

无框架纯前端 SPA — 原生 JavaScript + CSS Variables + Web Audio API + SpeechSynthesis

| 模块 | 职责 |
|------|------|
| `App` | 路由、导航、全局 UI |
| `Store` | localStorage 持久化（进度/错题/考试/排行） |
| `TheoryModule` | 刷题/考试/错题/法规 |
| `RadioModule` | 电台模拟（频率/旋钮/天线/PTT/音效） |
| `QsoModule` | 通联模拟（场景/状态机/TTS/评分） |
| `MorseModule` | 摩斯码（学习/竞技/模拟输入） |
| `FXModule` | 视觉特效（波纹/瀑布图/开机动画） |

## 项目结构

```
├── index.html                # 开发版（引用外部 JSON 题库）
├── CQ-HAM-Practice.html      # 单文件打包版（全内联，可离线）
├── cq-ham-practice/
│   ├── index.html
│   ├── assets/
│   │   ├── questions-a.json   # A 类 683 题
│   │   ├── questions-b.json   # B 类 1143 题
│   │   └── questions-c.json   # C 类 1282 题
│   └── _shared/fonts/         # Web 字体
└── bundle.py                  # 打包脚本
```

## 浏览器支持

Chrome 90+ / Edge 90+ / Safari 14+ / Firefox 88+ / 移动端 Chrome & Safari

## License

MIT
