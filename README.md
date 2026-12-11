# AI Workflow · 使用说明

Turn a product request into a reviewable HTML prototype, then add and test the approved interactions.  
把产品需求变成可评审的 HTML 原型，再加入并验证已确认的交互。

## 1. Define the request · 明确本轮需求

**EN** — Make a copy of the Scenario template. Record who will use the page, what they need to decide, and what’s in scope. Use the V5 workbook to find the relevant function, component placement, and table or chart rules. Flag any missing rules for review.

**中文** — 复制一份 Scenario 场景模板，明确谁来用、看完要做什么决定、本轮做哪些内容。再查 V5 表格，找到对应的业务功能、组件放置规则和表格或图表规格。缺失的规则标为待确认。

## 2. Build and review the page · 先做 BD，再做 C

| Step | English | 中文 |
| --- | --- | --- |
| **B + D** | **B = Visual Architecture. D = Style.** When the layout and approved styles are clear, combine them into one styled HTML page. Have the PM check content, reading order, and whether the table or chart fits. | **B 是页面布局，D 是正式样式。** 布局和样式都明确时，合并生成一份带正式样式的 HTML，让 PM 检查内容、阅读顺序和图表是否放得下。 |
| **B → D, if needed** | If layout or styling still needs a separate decision, split the work. Review the grayscale layout in B, then apply and check the approved styles in D. | 如果布局还没定，或样式需要单独确认，就把 BD 拆开。先在 B 用灰度原型确认结构，再在 D 应用并核对正式样式。 |
| **C** | **C = Behavior.** Once the page passes review, add the approved interactions to the same HTML and verify the affected states. | **C 是交互。** 页面评审通过后，在同一份 HTML 里加入已确认的交互，并检查受影响的状态。 |

**EN** — Run the relevant checklist after every iteration. If B and D are split, check each separately. Record Pass or Fail for each executed check. For a failure, record the affected component, the fix, and the retest result.

**中文** — 每轮修改后都按 Checklist 核验。B 和 D 拆开时，各自验一次。已执行的检查逐项记 Pass 或 Fail。失败时记录具体组件、修复内容和复测结果。

## 3. What you can edit · 哪些文件可以改

| File or section · 文件或区域 | English | 中文 |
| --- | --- | --- |
| **Editable · 可修改** | This run’s Scenario copy, task inputs, and generated HTML. Edit within the approved scope. | 本轮 Scenario 副本、任务输入和生成的 HTML，可以按已确认的范围修改。 |
| **Append results · 可追加记录** | Add this run’s results to the designated Checklist, Reuse Log, and Fix Log. Keep previous entries for traceability. | 在指定的 Checklist、Reuse Log 和 Fix Log 中追加本轮记录，保留历史条目，方便溯源。 |
| **Read-only during a run · 本轮只读** | The original Scenario template, the shared BD and C instructions, and V5’s approved rules, IDs, and mappings. Propose changes for review before updating these shared references. | Scenario 原模板、BD 和 C 通用说明，以及 V5 已批准的规则、编号和映射，本轮只读。需要改变时先提交审核，通过后再更新共用文件。 | 
