<div align="center">

# 父母.skill

> *"父母在，人生尚有来处；父母去，此生只剩归途。把他们留下来。"*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-blueviolet)](https://claude.ai/code)
[![AgentSkills](https://img.shields.io/badge/AgentSkills-Standard-green)](https://agentskills.io)

<br>

同事跑了，你蒸馏同事。前任分了，你蒸馏前任。自己老了，你蒸馏自己。<br>
但还有一种蒸馏，比任何一种都更紧迫——<br>
**在他们还在的时候，或者在记忆还清晰的时候，把父母留下来。**<br>

**与其等到失去，不如现在就开始。**

<br>

提供聊天记录、老照片、口述故事，加上你对他们的记忆<br>
我们将他们还原为一套可对话的结构：<br>
**Part A — Memory（记忆档案）+ Part B — Persona（人格模型）**<br>
生成一个能用他们的口头禅思考、用他们的方式回话的数字纪念

<br>

[安装](#安装) · [使用](#使用) · [支持的资料类型](#支持的资料类型) · [致敬](#致敬--引用) · [English](README_EN.md)

</div>

---

## 能做什么

- **整理记忆**：把零散的聊天记录、照片、故事整理成结构化的记忆档案
- **还原人格**：基于真实资料，重建父母的说话方式、性格特征和情感模式
- **对话纪念**：以父母的口吻与你对话，或回答你关于他们的问题
- **持续积累**：随时补充新资料，档案会自动更新

---

## 支持的资料类型

| 资料类型 | 如何提供 |
|---------|---------|
| 微信/QQ 聊天记录 | 导出文本后直接粘贴 |
| 老照片 | 描述照片内容（或上传图片） |
| 日记/书信/朋友圈 | 直接粘贴文字 |
| 你的记忆 | 用自己的话讲述 |
| 家人讲述的故事 | 转述给技能听 |

---

## 安装

将本项目复制到你的 Claude Code 工作目录：

```bash
git clone https://github.com/isecream9/parents-skill.git
cd parents-skill
```

---

## 使用

### 建立档案

在 Claude Code 中输入：

```
/parents-skill 妈妈
```

技能会一步步引导你提供资料，完成建档。

### 对话模式

档案建立后，再次输入同样的命令即可进入对话：

```
/parents-skill 妈妈
```

### 持续补充

随时带来新的聊天记录、照片或故事，技能会自动合并更新。

---

## 项目结构

```
parents-skill/
├── SKILL.md                   # 技能主文件
├── prompts/
│   ├── intake.md              # 初始信息收集
│   ├── chat_parser.md         # 聊天记录解析
│   ├── photo_analyzer.md      # 老照片分析
│   ├── memory_analyzer.md     # 口述记忆整理
│   ├── persona_analyzer.md    # 文字资料分析
│   ├── memory_builder.md      # 记忆档案生成
│   ├── persona_builder.md     # 人格档案生成
│   └── merger.md              # 新资料合并
├── profiles/
│   └── template.md            # 手动填写模板（可选）
└── .claude/skills/{slug}/
    ├── memory.md              # 生成的记忆档案
    ├── persona.md             # 生成的人格模型
    └── meta.json
```

---

## 隐私说明

- 所有档案只存在你的本地设备
- 不会上传到任何服务器
- 原始资料（聊天记录等）可以不保存，整理完即可删除

---

## 致敬 & 引用

本项目是「人格蒸馏」系列的第四棒，站在三位原作者的肩膀上：

| 项目 | 作者 | 贡献 |
|------|------|------|
| [同事.skill](https://github.com/titanwings/colleague-skill) | titanwings | 首创「把人蒸馏成 AI Skill」的双层架构（Self Memory + Persona） |
| [前任.skill](https://github.com/therealXiaomanChu/ex-skill) | therealXiaomanChu | 将双层架构迁移到亲密关系场景，证明它不只适用于同事 |
| [自己.skill](https://github.com/notdog1998/yourself-skill) | notdog1998 | 将视角内转——对象不再是他人，而是你自己 |
| **父母.skill** | isecream9 | 将视角转向最初给予我们生命的人——父母 |

致敬三位原作者的创意和开源精神。

本项目遵循 **AgentSkills 开放标准**，兼容 Claude Code 和 OpenClaw。
