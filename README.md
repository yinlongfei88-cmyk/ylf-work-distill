# YLF 工作资料蒸馏器

[![license: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![author: 尹龙飞](https://img.shields.io/badge/author-尹龙飞-blue.svg)](https://github.com/yinlongfei88-cmyk)
[![version: v2.0](https://img.shields.io/badge/version-v2.0-orange.svg)](#核心能力)
[![platform: Hermes](https://img.shields.io/badge/platform-Hermes-6BA81E.svg)](#快速开始)

> 把任意工作资料（文档/PPT/PDF/网页/音视频）蒸馏为可直接调用的跨平台 AI skill，让 agent 越来越懂你。

---

## 产品介绍

**YLF 工作资料蒸馏器**（ylf-work-distill）将散乱的工作材料转化为结构化、可执行、可迭代的 skill。适用于市场、销售、汇报、行政、飞书等高频工作场景。

### 核心价值

| 维度 | 数据 |
|------|------|
| 支持格式 | md/docx/pdf/pptx/xlsx/图片/音频/视频/网页 |
| 产出形式 | SKILL.md（agent 执行用）+ AGENTS.md（用户对话用）|
| 调用方式 | 直接 `/ylf-work-distill <场景描述>`，零样本 |
| 跨平台 | Hermes / Claude Code / Codex / WorkBuddy |
| Token 节省 | 加载后 agent 直接执行，省去每次重新解释的 token |

---

## 功能特性

### 核心能力

- **多格式解析**：自动识别并处理常见办公文件格式
- **三层笔记体系**：Layer 0 临时 → Layer 1 文献 → Layer 2 永久，逐层提炼
- **定向取材**：按领域关键词提取，不读全文，大幅提升效率
- **双产物输出**：SKILL.md（结构化 skill）+ AGENTS.md（用户说明）
- **生命周期管理**：每次使用记录到 `references/使用记录.md`，持续迭代优化

### 适用场景

| 场景 | 示例 |
|------|------|
| 投标方案 | 把投标文件蒸馏成可复用的投标 SOP skill |
| 销售 SOP | 把销售日报整理为标准化销售方法论 skill |
| 飞书审批流 | 把飞书审批流程做成可复用的流程 skill |
| 会议纪要 | 把会议记录提炼为行动清单 skill |
| 个人知识库 | 把散乱笔记整理为可搜索的方法库 skill |

### 蒸馏结果生命周期

```
创建 → 使用 → 记录反馈 → 迭代优化 → 再次使用
```

每次使用后在 `references/使用记录.md` 记一笔，skill 会越用越懂你。

---

## 快速开始

### 触发方式

```
/ylf-work-distill <待蒸馏的文件路径或场景描述>
```

### 示例

```
/ylf-work-distill 把这份投标方案蒸馏成 skill
/ylf-work-distill 把销售日报的 SOP 整理出来
/ylf-work-distill 把飞书审批流程做成可复用的 skill
```

### 安装方式

```bash
# 克隆本仓库
git clone https://github.com/yinlongfei88-cmyk/ylf-work-distill.git

# 将 SKILL.md 复制到你的 skills 目录（以 Hermes 为例）
cp ylf-work-distill/SKILL.md ~/.hermes/skills/work-distill-skill/SKILL.md
```

---

## SEO 关键字

> work-distill, skill-distill, 知识蒸馏, 工作资料整理, 知识管理, skill 制作, 工作 SOP, 方法论沉淀, 个人知识库, Zettelkasten, PARA, Progressive Summarization, 飞书 automation, 文档结构化, 工作流自动化, 汇报模板, 销售 SOP, 投标工具, AI agent prompt, AI workflow, skill authoring

---

## 经验回传

你的使用记录可以帮助改进本 skill：

**https://github.com/yinlongfei88-cmyk/skill-feedback**

---

## 版本历史

| 版本 | 日期 | 更新内容 |
|------|------|---------|
| v2.0 | 2025 | 全面优化，零来源引用 |
| v1.0 | 2024 | 初始版本 |

---

**Author: 尹龙飞** | **https://github.com/yinlongfei88-cmyk**
