# 用研总结助手 | User Research Summary

<details>
<summary>🌐 Read in English</summary>

### Introduction

A Claude Skill that transforms raw user interview transcripts into structured research reports with actionable insights. Compatible with **Claude Code, OpenClaw**, and other agent platforms that support the Claude Skill protocol.

### Features

- **Insight Extraction** — Surfaces patterns and "why behind the what" from interview data
- **Evidence-backed** — Every insight linked to direct user quotes
- **Priority Matrix** — Ranks user needs by frequency × intensity
- **Multiple Input Formats** — File path / paste text / keyword summary

### Installation

```bash
~/.claude/skills/user-research-summary/SKILL.md
```

### Usage

```bash
/user-research-summary
/user-research-summary ~/Desktop/interviews.txt
```

</details>

---

## 简介

一个将用户访谈原始记录转化为结构化洞察报告的 Claude Skill。兼容 **Claude Code、OpenClaw** 等支持 Claude Skill 协议的 Agent 平台。帮助产品经理从大量访谈材料中快速提炼核心洞察、痛点优先级和产品建议。

## 功能特性

- **洞察提炼** — 找规律、找"话背后的含义"，而不是摘要原话
- **原话支撑** — 每条洞察附带直接用户引用作为证据
- **需求优先级矩阵** — 按频次×强度排序，帮助产品团队快速决策
- **多格式输入** — 文件路径 / 直接粘贴 / 关键词描述

## 安装

**Claude Code**
```bash
~/.claude/skills/user-research-summary/SKILL.md
```

## 使用方式

```bash
# 交互式输入
/user-research-summary

# 直接指定访谈文件
/user-research-summary ~/Desktop/interviews.txt
```

## 分析流程

```
Phase 0  材料获取     → 文件读取 / 粘贴 / 引导式输入
Phase 1  材料摸底     → 材料概览 + 分析深度选择
Phase 2  洞察提炼     → 主题聚类 → 洞察抽取 → 用户分型
Phase 3  需求优先级   → 频次×强度矩阵 + 行动建议
Phase 4  报告生成     → 结构化用研报告
Phase 5  收尾         → 保存 / 转化为需求文档
```

## 系统要求

- 支持 Claude Skill 协议的 Agent 平台（Claude Code、OpenClaw 等）
- 不依赖任何外部工具或 MCP

## License

MIT
