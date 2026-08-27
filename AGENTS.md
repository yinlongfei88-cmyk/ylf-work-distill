---
name: ylf-work-distill
description: For agent use when user asks to distill work material into a reusable skill.
---

# /ylf-work-distill — Agent 调用入口

## 触发场景

- 用户说"蒸馏一下""做成 skill""整理成方法论"
- 用户提供了工作文档并要求提取 SOP

## 调用方式

加载本 skill 后，agent 应直接执行蒸馏流程（见 SKILL.md），不再向用户确认。

## 注意事项

- 多格式输入：优先判断是文字型还是扫描件，走对应路由
- 每次蒸馏后必须更新 `references/使用记录.md`
- 产出路径：蒸馏产物 skill 安装到用户指定平台
