# 🎯 市场总监年度经营规划 Agent Skill

> **Marketing Director Annual Planning Agent**  
> 基于中国企业年度经营规划实战体系，专为市场总监设计的 AI 规划助手

---

## 📖 简介

本 Skill 将 S2P六步法（Strategy to Plan）框架，以及PEST、波特五力、BSC、KSF等经典管理工具，封装为可直接调用的 Agent Skill，让市场总监在与 AI 对话时，能获得专业、结构化的年度规划支持。

**适用角色**：市场总监、品牌总监、CMO、营销VP

---

## ✨ 核心能力

| 场景 | 能力 |
|------|------|
| 📊 年度环境分析 | PEST宏观分析、行业五力、SWOT综合判断 |
| ⚔️ 竞争策略规划 | 竞品画像、KSF识别、竞争模式选择 |
| 🎯 目标设定 | BSC四维分解、SMART量化、上下博弈 |
| 💰 营销预算 | 目标任务法、渠道分配、费效比管控 |
| 🚀 执行落地 | 流程/组织/激励体系、月度经营检讨 |
| 🔄 过程纠偏 | N/(12-N)滚动预测、竞品预警、年度复盘 |

---

## 🔌 兼容性

| 平台 | 支持 | 使用方式 |
|------|------|---------|
| **Claude Code** | ✅ | 直接加载 SKILL.md |
| **Gemini CLI** | ✅ | system prompt 方式 |
| **Claude API** | ✅ | system message 注入 |
| **GPT-4o API** | ✅ | system message 注入 |
| **Grok API** | ✅ | system message 注入 |
| **claude.ai** | ✅ | 上传技能或作为 Project 指令 |

---

## 📁 文件结构

```
marketing-director-annual-planning/
├── SKILL.md                          # 主技能文件（入口）
└── references/
    ├── env-analysis.md               # 环境分析工具（PEST/五力/SWOT）
    ├── competitive-strategy.md       # 竞争策略规划全流程
    ├── targets-and-kpi.md            # 目标设定与KPI体系
    ├── budget-planning.md            # 营销预算编制方法
    └── execution-platform.md        # 执行平台与过程管理
```

---

## 🚀 快速开始

### 方式一：Claude Code（推荐）

```bash
# 1. 克隆仓库
git clone https://github.com/your-username/marketing-director-skill.git

# 2. 在 Claude Code 中加载技能
# 将 SKILL.md 路径配置到 .claude/skills/ 目录

# 3. 开始对话
claude "帮我做2025年的竞争对手分析框架"
```

### 方式二：Gemini CLI

```bash
# 1. 将 SKILL.md 内容作为 system prompt
cat SKILL.md > system-prompt.txt

# 2. 使用 Gemini CLI
gemini -s system-prompt.txt

# 3. 开始对话
> 帮我规划2025年营销预算，目标增长20%
```

### 方式三：API 调用（通用，支持 GPT/Claude/Grok/Gemini）

```python
import anthropic
import os  # ✅ 始终从环境变量读取密钥，勿硬编码

# 读取 SKILL.md 作为 system prompt
with open("SKILL.md", "r", encoding="utf-8") as f:
    skill_content = f.read()

# Claude API 示例
client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=2000,
    system=skill_content,
    messages=[
        {"role": "user", "content": "帮我做2025年年度营销环境分析，行业是SaaS软件"}
    ]
)
print(response.content[0].text)
```

```python
# OpenAI GPT-4o 示例
from openai import OpenAI
import os

with open("SKILL.md", "r", encoding="utf-8") as f:
    skill_content = f.read()

client = OpenAI(api_key=os.environ["OPENAI_API_KEY"])  # ✅ 使用环境变量
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {"role": "system", "content": skill_content},
        {"role": "user", "content": "帮我制订竞争对手分析框架，我们是一家B2B企业服务公司"}
    ]
)
print(response.choices[0].message.content)
```

```python
# Google Gemini API 示例
import google.generativeai as genai
import os

with open("SKILL.md", "r", encoding="utf-8") as f:
    skill_content = f.read()

genai.configure(api_key=os.environ["GEMINI_API_KEY"])  # ✅ 使用环境变量
model = genai.GenerativeModel(
    model_name="gemini-1.5-pro",
    system_instruction=skill_content
)
response = model.generate_content("2025年营销目标怎么用BSC分解？")
print(response.text)
```

```python
# Grok API 示例（兼容 OpenAI SDK）
from openai import OpenAI
import os

with open("SKILL.md", "r", encoding="utf-8") as f:
    skill_content = f.read()

client = OpenAI(
    api_key=os.environ["XAI_API_KEY"],  # ✅ 使用环境变量
    base_url="https://api.x.ai/v1"
)
response = client.chat.completions.create(
    model="grok-2",
    messages=[
        {"role": "system", "content": skill_content},
        {"role": "user", "content": "帮我分析一下消费品行业的年度营销竞争策略"}
    ]
)
print(response.choices[0].message.content)
```

---

## 💡 典型使用场景

```
用户：我是一家B2B SaaS公司的市场总监，帮我设计2025年的年度营销规划框架

AI（加载技能后）：
好的，我先帮你梳理年度规划的核心框架。基于S2P六步法，你的规划应该包含...
[给出完整的结构化框架，从环境分析到执行平台]
```

```
用户：我们的竞争对手最近在大量投放信息流广告，怎么应对？

AI：这属于"防范潜在型"竞争问题。我来帮你分析...
首先，让我们判断竞品投放行为的战略意图...
[给出系统性竞争应对策略]
```

```
用户：老板要我做一个年度营销预算，我应该怎么写？

AI：年度营销预算的编制核心是"先有目标，再有预算"...
[引导用户从目标出发，逐步构建预算方案]
```

---

## 🔧 高级用法：加载参考文档

对于深度规划场景，可以将 references/ 下的文档一并注入：

```python
import os

# 加载主技能 + 所有参考文档
skill_dir = "marketing-director-annual-planning"
context = ""

with open(f"{skill_dir}/SKILL.md", "r", encoding="utf-8") as f:
    context += f.read() + "\n\n---\n\n"

for ref_file in os.listdir(f"{skill_dir}/references"):
    with open(f"{skill_dir}/references/{ref_file}", "r", encoding="utf-8") as f:
        context += f.read() + "\n\n---\n\n"

# 使用 context 作为 system prompt
```

---

## 📝 版本说明

- **v1.0**：基于中国企业年度经营规划实战体系构建
- 框架来源：S2P六步法、BSC平衡计分卡、PEST、波特五力、KSF关键成功因素
- 内容领域：B2B/B2C 通用，中国市场背景

---

## 🤝 贡献

欢迎提交 PR 或 Issue，共同完善市场总监规划工具体系。

---

## 📄 License

MIT License — 可自由用于商业和非商业场景
