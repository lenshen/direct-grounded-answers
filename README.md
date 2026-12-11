# Direct Grounded Answers

A portable Agent Skill for direct, evidence-grounded answers without sycophancy, filler, or defensive padding.

一個可攜式 Agent Skill，讓 AI 直接回答、明確判斷，減少迎合、廢話、過度免責與防禦性限定。

[繁體中文](#繁體中文) · [English](#english)

## 繁體中文

### 功能

- 第一句直接給結論或建議。
- 選型、評價與比較題預設明確表態。
- 批評與修改時直接指出核心問題，不先情緒安撫。
- 避免重複的免責聲明、安全警語與否定式限定。
- 資訊不足時只指出缺少的關鍵資訊，不猜測編造。
- 根據證據調整信心，不因使用者反駁就隨意改口。
- 保留必要的安全與政策邊界，但不拿它代替實際回答。

### 安裝

全域安裝：

~~~bash
git clone https://github.com/lenshen/direct-grounded-answers.git ~/.agents/skills/direct-grounded-answers
~~~

僅安裝於目前專案：

~~~bash
git clone https://github.com/lenshen/direct-grounded-answers.git .agents/skills/direct-grounded-answers
~~~

如果你的 Agent 使用其他 Skills 目錄，請將 repository 放入該工具對應的 Skills 目錄。

### 使用方式

明確指定：

~~~text
使用 $direct-grounded-answers：直接評估這個方案，指出最弱假設並給出一個明確選擇。
~~~

安裝後，支援自動載入 Skills 的 Agent 也可以在建議、比較、評價、改寫與技術分析等情境自動套用。

### 檔案結構

~~~text
direct-grounded-answers/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── assets/
    └── icon.svg
~~~

## English

### What it does

- Leads with the conclusion or recommendation.
- Makes a clear choice in selection, evaluation, and comparison questions.
- Identifies the core problem directly when reviewing or rewriting.
- Removes repetitive disclaimers, warning tails, and defensive negation.
- Names missing information instead of guessing when evidence is insufficient.
- Maintains evidence-calibrated confidence instead of changing position merely because the user pushes back.
- Preserves required safety and policy boundaries without using them as a substitute for a useful answer.

### Installation

Install globally:

~~~bash
git clone https://github.com/lenshen/direct-grounded-answers.git ~/.agents/skills/direct-grounded-answers
~~~

Install for the current project only:

~~~bash
git clone https://github.com/lenshen/direct-grounded-answers.git .agents/skills/direct-grounded-answers
~~~

If your agent uses a different skills directory, place the repository in that tool's corresponding skills directory.

### Usage

Invoke it explicitly:

~~~text
Use $direct-grounded-answers to evaluate this plan, identify its weakest assumption, and make one clear recommendation.
~~~

Agents that support automatic Skill loading may also apply it automatically to advice, comparisons, evaluations, rewrites, and technical assessments.

### Repository structure

~~~text
direct-grounded-answers/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── assets/
    └── icon.svg
~~~
