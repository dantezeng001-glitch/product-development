# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-05-28

### Added

- 三种入口路径：录音文字稿（路径 A）、简短目标描述（路径 B）、已有中间产物（路径 C）
- 6 步流水线：录音分析 → 产品方案 → 追问补全 → PRD → 技术文档 → 代码实施
- 4 个 prompt 模板：step1 录音分析、step2 产品方案、step4 PRD 生成、step5 技术文档
- 8 个专业角色定义：后端架构师、前端架构师、UI/UX 设计师、AI 集成工程师、DevOps 工程师、API 测试工程师、合规审查员、性能优化师
- 业务上下文系统：context/ 目录支持按公司加载背景信息
- 关键步骤暂停确认机制（产品方案、PRD、技术文档三个确认节点）
- 异常处理与恢复策略（回退、重做、跳过）
