<div align="center">

# Product Development

**从业务需求到可运行 Demo 的全流程 pipeline。**

通过 subagent 调度 8 个专业角色，端到端完成产品开发全链路。

[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-Compatible-blueviolet)](https://skills.sh)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

```
npx skills add dantezeng001-glitch/product-development
```

</div>

---

## 核心功能

- **三种入口**：提供访谈录音走完整流程 / 简短描述项目目标由 AI 引导 / 已有 PRD 等中间产物直接切入
- **6 步流水线**：录音分析 → 产品方案 → 追问补全 → PRD → 技术文档 → 代码实施
- **8 个专业角色**：后端架构师、前端架构师、UI/UX 设计师、AI 集成工程师、DevOps 工程师、API 测试工程师、合规审查员、性能优化师
- **人在回路**：关键步骤暂停等用户确认方向，避免走偏
- **业务上下文系统**：`context/` 目录存放公司信息，按需加载

---

## 流程总览

```mermaid
flowchart TD
    Input["用户输入"] --> Step0{"Step 0\n入口路由"}
    Step0 -->|"大段录音文字稿"| PathA["路径A: 完整流程"]
    Step0 -->|"简短项目目标"| PathB["路径B: 需求引导"]
    Step0 -->|"已有PRD/方案"| PathC["路径C: 中间切入"]
    PathA --> S1["Step 1: 录音分析"]
    S1 --> S2
    PathB --> Discovery["3轮追问 → 需求摘要"]
    Discovery --> S2["Step 2: 产品方案"]
    PathC --> Jump["识别产物 → 跳到对应步骤"]
    S2 --> C1{{"用户确认方向"}}
    C1 --> S3["Step 3: 追问补全\n（仅路径A）"]
    S3 --> S4
    C1 -->|"路径B跳过Step3"| S4["Step 4: PRD生成"]
    S4 --> C2{{"用户确认PRD"}}
    C2 --> S5["Step 5: 技术文档"]
    S5 --> C3{{"用户确认技术方案"}}
    C3 --> S6["Step 6: 开发实施"]
    S6 --> Demo["可运行Demo"]
    Jump --> S2
    Jump --> S4
    Jump --> S5
    Jump --> S6
```

---

## 目录结构

```
product-development/
├── SKILL.md                              # 主指令文件
├── test-prompts.json                     # 测试用例
├── prompts/
│   ├── step1-interview-analysis.md       # 录音分析 prompt
│   ├── step2-product-solution.md         # 产品方案 prompt
│   ├── step4-prd-generation.md           # PRD 生成 prompt
│   └── step5-tech-doc.md                 # 技术文档 prompt
├── roles/
│   ├── backend-architect.md              # 后端架构师
│   ├── frontend-architect.md             # 前端架构师
│   ├── ui-ux-designer.md                 # UI/UX 设计师
│   ├── ai-integration-engineer.md        # AI 集成工程师
│   ├── devops-engineer.md                # DevOps 工程师
│   ├── api-test-engineer.md              # API 测试工程师
│   ├── compliance-reviewer.md            # 合规审查员
│   └── performance-optimizer.md          # 性能优化师
└── context/
    └── README.md                         # 业务上下文使用说明
```

---

## 使用示例

> **用户**："我有一段业务访谈的录音文字稿，帮我从头开始做产品开发"
>
> Skill 走路径 A：分析录音 → 生成产品方案 → 追问补全 → PRD → 技术文档 → 代码实施

> **用户**："我想做一个内部知识库管理工具"
>
> Skill 走路径 B：3 轮追问理清需求 → 生成产品方案 → 用户确认 → PRD → 技术文档 → 代码

> **用户**："我已经有 PRD 了，直接帮我生成技术文档"
>
> Skill 走路径 C：识别 PRD 产物 → 跳到 Step 5 → 技术文档 → 代码实施

---

## 配置

### 业务上下文

`context/` 目录用于存放公司/品牌的业务背景信息，Skill 在执行时按需加载。

添加方式：

1. 在 `context/` 下新建 `your-company.md`
2. 按模板填写品牌概览、产品线、核心流程等信息
3. 在 `SKILL.md` 的业务上下文表格中注册

详见 [context/README.md](context/README.md)。

---

## 产出结构

执行完整流程后，生成以下目录：

```
{project}/
├── docs/
│   ├── 01-录音分析报告.md
│   ├── 02-产品方案.md
│   ├── 03-PRD.md
│   ├── 04-TECH_DESIGN.md
│   ├── 05-MOCK_SERVICES.md
│   └── 06-ACCEPTANCE.md
├── src/
│   ├── backend/
│   ├── frontend/
│   └── mock-server/
├── DEMO_DATA/
├── .env
└── README.md
```

---

## 迭代记录

见 [CHANGELOG.md](CHANGELOG.md)。

---

## 许可证

MIT
