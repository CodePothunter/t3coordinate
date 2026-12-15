# T3 Code 中文开发流程

## Phase Index

使用简体中文沟通和记录。先读 AGENTS.md 和相关领域文档。运行 `python3 .trellis/scripts/get_context.py` 核对任务、分支和已有改动。用 `python3 .trellis/scripts/get_context.py --mode phase --step 1.4 --platform codex` 查看指定步骤。

1. **计划**（1.0–1.3）明确范围、依赖、风险及可验证的验收条件。
2. **独立审查计划**（1.4–1.5）由未参与制定计划的审查者只读评审，解决阻塞项并复审通过后开始。
3. **尽量并行执行**（2.1）按依赖和文件边界拆分，串行处理共享写入，主代理负责集成。
4. **独立审查实现**（2.2–2.3）由未参与实现的新审查者只读检查完整变更。执行者负责修复，修复后复审。
5. **验收**（3.1–3.5）主代理逐项核对验收证据，再按授权提交和收尾。

纯咨询直接用中文回答。开发任务即使不建档也执行以上流程。若无法获得独立审查，明确报告阻塞，不能把自查记为独立通过。子代理只完成分配的工作，不递归派发。

[workflow-state:no_task]
用中文回答。开发前先计划并独立审查计划，按 1.0 确定是否建档。
[/workflow-state:no_task]

[workflow-state:task_error]
当前任务无法读取。先核实任务路径和 task.json，恢复后再继续。
[/workflow-state:task_error]

[workflow-state:planning]
用中文完善计划和验收条件。按 1.4 独立审查计划，通过后才能启动和实施。
[/workflow-state:planning]

[workflow-state:planning-inline]
用中文制定计划，按 1.4 请独立审查者评审通过后再实施。
[/workflow-state:planning-inline]

[workflow-state:in_progress]
按 2.1 尽量并行执行，集成后按 2.2 独立审查实现，按 3.1 逐项验收。中文报告。提交前按 3.4 使用 git-commit-format。
[/workflow-state:in_progress]

[workflow-state:in_progress-inline]
主代理实施，可并行运行互不干扰的检查。独立审查实现后逐项验收，用中文报告。提交前按 3.4 使用 git-commit-format。
[/workflow-state:in_progress-inline]

[workflow-state:completed]
用中文报告验收结果，按 3.5 收尾。未获授权不提交。
[/workflow-state:completed]

## Phase 1: Plan

#### 1.0 创建任务
已有任务先核对状态。用户同意建档后运行 `python3 .trellis/scripts/task.py create "中文标题" --slug <slug>`，以输出目录作为 TASK_DIR。此时不运行 start。

#### 1.1 需求和计划
使用 trellis-brainstorm 梳理目标、非目标、影响范围、执行顺序及每项验收方法，写入任务目录的 prd.md。复杂任务增加 design.md 和 implement.md，说明接口、风险、并行分工和集成顺序。

#### 1.2 调研
用 `python3 .trellis/scripts/get_context.py --mode packages` 定位包。查阅 AGENTS.md 对应的内部文档、现有实现和相关规范。可并行开展独立只读调研。

#### 1.3 准备上下文
分别为 implement 和 check 选择真实相关文件，运行 `python3 .trellis/scripts/task.py add-context "$TASK_DIR" <implement或check> <文件> "用途"`，再运行 `python3 .trellis/scripts/task.py validate "$TASK_DIR"`。计划和研究资料仅保留在本地。

#### 1.4 独立审查计划
请未参与制定计划的独立审查者只读对照原始需求，检查覆盖范围、依赖、写入冲突、回归风险和验收可行性。记录结论，修订后复审。通过且上下文有效后才运行 `python3 .trellis/scripts/task.py start "$TASK_DIR"`。

#### 1.5 启动条件
确认计划审查通过、验收标准明确、上下文完整且已建档任务处于 in_progress。范围变化时返回 1.1 并重新审查。

## Phase 2: Execute

#### 2.1 尽量并行执行
加载 trellis-before-dev。将无依赖且写入范围互斥的工作并行交给执行者，说明任务路径、职责、输入、输出和验证方式。共享文件或前后依赖串行处理。主代理检查合并后的完整差异，保留用户已有改动。

#### 2.2 独立审查实现
执行者先用 trellis-check 自查。另请未参与实现的新审查者只读对照需求、计划和完整差异，核查正确性、回归、跨端影响及测试缺口。列出位置、严重程度和复现证据。由执行者修复，再独立复审，阻塞项清零后进入 3.1。

#### 2.3 回退
实现问题回到 2.1，需求或方案问题回到 1.1。只修改本任务涉及的内容，保留无关工作。

## Phase 3: Finish

#### 3.1 逐项验收
主代理在集成结果上按计划逐条验证，记录条件、命令或操作、预期、实测和结论。按 AGENTS.md 运行针对性检查，界面变化须在真实客户端验证。失败则修复、复审并重验，未验证项说明原因，不标为通过。

#### 3.2 复盘
反复出现的问题用 trellis-break-loop 分析根因和预防措施。

#### 3.3 规范维护
用 trellis-update-spec 评估是否需要更新长期规范。新增改动也要审查和验收。

#### 3.4 提交
验收通过且用户授权提交后，必须读取并使用 .agents/skills/git-commit-format/SKILL.md。核对 git status、差异和暂存区，只暂存本任务文件。标题示例为“📝【文档】：完善中文开发流程”。不自动提交计划、归档或日志，不擅自推送。

#### 3.5 收尾
中文报告实际改动、独立审查结论、验收证据和遗留风险。需要归档时使用 trellis-finish-work，日志和任务记录留在本地。
