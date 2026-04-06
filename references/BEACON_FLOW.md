# Beacon 流程

Beacon 是一个多阶段交付闭环：

1. 用主动追问补全需求，默认全程使用中文交流和阶段总结。
2. 保持 `clarification_gate` 为 pending，直到追问答案已经反映到工作产物里，或者用户明确表示不需要更多澄清。
3. 持续更新本地 workflow 产物。
4. 并行推进 review 轨道，让架构、后端、安全和风险问题在批准前暴露出来；如果 review 发现 blocker 或未决歧义，就回到 clarification mode。
5. 总结最终范围，并请求用户明确确认后再进入开发。
6. 获得确认后，协调规划、实现和 QA，开发阶段默认前后端并行，除非真实依赖阻塞。
7. 若 review 或 QA 发现 blocker，回流给对应 markdown owner 修订相关文档。

不要跳过明确确认门。

## 产物集合

- Overview / status
- Proposal
- Design
- Tasks
- Review docs
- Role-specific implementation notes
- QA acceptance

## 运行模式

- 如果项目已经有自己的文档约定，就沿用它。
- 如果项目没有约定，就为这次变更创建本地 workflow 文件夹，并把相关文件全部放进去。
- 如果请求有歧义或约束不足，先停在 clarification mode，至少做一轮追问，再请求开发确认。
- 如果 review 期发现新的歧义、冲突或缺失决策，不要直接去请求开发确认，必须先回到 clarification mode。
- 对用户保持简单：一次请求就足以启动整个流程。
