# The Talk

> 用脱口秀/相声演员的风格，帮你缓解职场焦虑和日常压力。

![WorkBuddy Skill](https://img.shields.io/badge/WorkBuddy-Skill-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Version](https://img.shields.io/badge/version-1.0.0-orange)

---

## 是什么

**The Talk** 是一个 WorkBuddy Skill，让 AI 以脱口秀/相声演员的风格和你对话——用笑声化解焦虑，用幽默重新看待压力。

就像乔布斯会设计的那样：**一个词，说清楚所有事。**

---

## 功能亮点

| 功能 | 说明 |
|------|------|
| 🎭 单演员模式 | 选择一位演员，全程以其风格对话 |
| 🎪 多演员同台 | 2-3 位演员同时"上场"，对话、调侃、互相捧哏 |
| 🎮 互动剧情 | 选择剧情走向，在笑声中演练应对方式 |
| 💼 职场专项 | 针对加班、KPI、汇报演讲等场景 |
| 💬 日常解压 | 随便聊聊，用幽默视角看待生活 |

---

## 内置演员

| 演员 | 风格 |
|------|------|
| 付航 | 激情碎嘴、北京胡同味儿 |
| 郭德纲 | 天津相声、慢条斯理抖包袱 |
| 于谦 | 沉稳捧哏、句句戳心 |
| 岳云鹏 | 憨厚耍宝、委屈巴巴 |
| 李诞 | 丧文化、佛系金句 |
| 王建国 | 冷笑话、谐音梗 |
| 杨笠 | 犀利洞察、怼人式安慰 |

> 用户可以随时在 `references/actors.md` 中添加自己喜欢的演员风格。

---

## 使用方法

### 安装

在 WorkBuddy 中导入本 Skill：

1. 下载 `the-talk.zip`
2. 在 WorkBuddy 中：「Skills」→「安装 Skill」→ 选择 zip 文件
3. 安装完成！

### 开始对话

直接对 WorkBuddy 说：

```
用李诞的风格安慰我，我今天加班到崩溃
```

```
多演员模式，让郭德纲和于谦一起跟我聊
```

```
开始互动剧情
```

---

## 互动剧情场景

| ID | 场景 | 适合情绪 |
|----|------|---------|
| S01 | 老板又找你谈话了 | 职场压力 |
| S02 | 汇报演讲前夜 | 演讲焦虑 |
| S03 | 加班到崩溃的夜晚 | 疲惫想辞职 |
| S04 | 同事关系危机 | 人际焦虑 |
| S05 | 周末干什么 | 日常解压 |
| S06 | KPI完不成了 | 绩效焦虑 |

> 用户可以随时在 `references/scenarios.md` 中添加自己的剧情场景。

---

## 自定义扩展

**添加新演员：** 编辑 `references/actors.md`，按模板新增。

**添加新剧情：** 编辑 `references/scenarios.md`，按模板新增。

**修改默认演员：** 编辑 `SKILL.md`，将默认演员改为你喜欢的。

---

## 文件结构

```
the-talk/
├── SKILL.md              ← 主流程控制
├── LICENSE               ← MIT 开源协议
├── README.md             ← 本文件
├── references/
│   ├── actors.md         ← 演员风格详细定义
│   └── scenarios.md      ← 互动剧情场景库
└── scripts/
    └── interactive.py    ← 互动剧情引擎（可选）
```

---

## 开源协议

[MIT License](LICENSE) — 自由使用、修改、分发。

---

## 贡献

欢迎提交 PR 添加新演员、新剧情场景！

1. Fork 本仓库
2. 创建你的分支 (`git checkout -b feature/new-actor`)
3. 提交修改 (`git commit -m 'Add new actor: XXX'`)
4. 推送分支 (`git push origin feature/new-actor`)
5. 提交 Pull Request

---

## 作者

由 WorkBuddy AI 辅助创建 ✨

> Inspired by Steve Jobs: "One word. That's all it takes."
