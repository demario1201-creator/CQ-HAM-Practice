<div align="center">

# 📻 CQ 火腿练习场

**面向业余无线电爱好者的沉浸式学习平台**

理论刷题 · 虚拟电台 · 通联模拟 · 摩斯电码竞技场

[![Question Bank](https://img.shields.io/badge/Question_Bank-3108-22c55e?style=for-the-badge&labelColor=gray)]()
[![Pure Frontend](https://img.shields.io/badge/Pure_Frontend-SPA-0ea5e9?style=for-the-badge&labelColor=gray)]()
[![License](https://img.shields.io/badge/License-MIT-eab308?style=for-the-badge&labelColor=gray)]()

```
      📡 .-- .- ...   ...   -.-. .--
       -.-. --.-     .-- .--
      ---       ---       ---
    ))))))    ))))))  ))))))
   ╔══════════════════════╗
   ║  CQ CQ CQ de BG1ABC ║
   ╚══════════════════════╝
```

</div>

---

## ✨ 功能特性

<table>
<tr>
<td width="50%" valign="top">

### 📚 理论刷题

**完整题库**
- A/B/C 三类共 **3108 题**，覆盖入门到高级操作证考试
- 按知识点筛选、顺序/随机模式、即时判分

**模拟考试**
- 30 题随机组卷
- 可选倒计时（无限制 / 20~90 分钟）
- 成绩记入排行榜

**智能复习**
- 自动收录错题，支持「再做一次」
- 已掌握标记、学习进度追踪

</td>
<td width="50%" valign="top">

### 🎛️ 虚拟电台

**写实 UI**
- 手持电台外观：旋钮调频、PTT 发射
- VU/S 表动态指示、分段式可拖拽天线

**全功能模拟**
- A/B/C 等级切换、频率合规检查
- Web Audio API 实时合成音效

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📡 通联模拟

**递进场景**
- 基础通联 → Q 简语 → 全简语
- PTT 状态机 + TTS 语音模拟

**智能评分**
- 打断检测、100 分制评分
- 实时反馈、场景化指导

</td>
<td width="50%" valign="top">

### ⚡ 摩斯电码竞技场

**学习系统**
- 字符对照表 + 速记技巧 + 分级练习
- WPM 可调音频播放

**限时挑战**
- 30s/60s/120s 极限挑战
- COMBO 连击系统、实时 WPM 统计
- 新纪录标识、排行榜

**模拟输入**
- 空格键 / 虚拟电键发码
- 实时解码、参数可配置

</td>
</tr>
</table>

---

## 🚀 快速开始

### 方式一：本地运行

```bash
# 克隆仓库
git clone https://github.com/your-username/cq-ham-practice.git

# 进入目录
cd cq-ham-practice

# 启动本地服务器（Python 3）
python3 -m http.server 8080

# 打开浏览器访问
# http://localhost:8080/
```

### 方式二：直接打开

将 `cq-ham-practice/index.html` 拖入浏览器即可运行（部分功能需 HTTP 服务器）。

> ⚠️ 题库 JSON 通过 fetch 加载，建议通过 HTTP 服务器访问以获得完整体验。

---

## 🏗️ 技术架构

<table>
<tr>
<th>技术</th>
<th>说明</th>
</tr>
<tr>
<td><strong>架构</strong></td>
<td>无框架纯前端 SPA（Single Page Application）</td>
</tr>
<tr>
<td><strong>核心</strong></td>
<td>原生 JavaScript + CSS Variables + Hash Router</td>
</tr>
<tr>
<td><strong>音频</strong></td>
<td>Web Audio API 实时合成（无需音频文件）</td>
</tr>
<tr>
<td><strong>语音</strong></td>
<td>SpeechSynthesis API TTS 语音模拟</td>
</tr>
<tr>
<td><strong>存储</strong></td>
<td>localStorage 持久化（进度/错题/设置/排行）</td>
</tr>
</table>

### 模块划分

```
┌─────────────────────────────────────────────────────────────┐
│                         App (核心)                           │
│  路由系统 · 导航控制 · 全局 UI · 生命周期管理                    │
├─────────────────────────────────────────────────────────────┤
│   Store (数据层)                                             │
│   localStorage 持久化 · 进度追踪 · 错题管理 · 排行榜            │
├───────────────┬───────────────┬───────────────┬─────────────┤
│ TheoryModule  │  RadioModule  │  QsoModule    │ MorseModule │
│    理论刷题    │    虚拟电台    │   通联模拟     │ 摩斯电码    │
│    模拟考试    │    频率调节    │   场景对话     │ 限时挑战    │
│    错题复习    │    PTT 发射   │   TTS 语音     │ 模拟输入    │
├───────────────┴───────────────┴───────────────┴─────────────┤
│                     FXModule (视觉特效)                       │
│               波纹动画 · 瀑布图 · 开机动画                      │
└─────────────────────────────────────────────────────────────┘
```

---

## 📁 项目结构

```
cq-ham-practice/
├── index.html              # 主应用（含全部 HTML/CSS/JS）
├── lucide.min.js           # 图标库（本地化）
└── assets/
    ├── questions-a.json    # A 类题库（683 题）
    ├── questions-b.json    # B 类题库（1143 题）
    └── questions-c.json    # C 类题库（1282 题）
```

---

## 🌐 浏览器支持

| Chrome | Edge | Safari | Firefox | 移动端 |
|:------:|:----:|:------:|:-------:|:------:|
| 90+    | 90+  | 14+    | 88+     | ✅     |

---

## 🎯 路线图

- [ ] 支持 PWA 离线使用
- [ ] 题库在线更新机制
- [ ] 多语言支持（i18n）
- [ ] 摩斯电码在线对战模式
- [ ] 真实通联录音练习

---

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建功能分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'Add amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 创建 Pull Request

---

## 📄 许可证

本项目基于 [MIT](LICENSE) 许可证开源。

---

<div align="center">

**Made with ❤️ for Amateur Radio Enthusiasts**

如果这个项目对你有帮助，欢迎 ⭐ Star 支持！

</div>