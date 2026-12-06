# EP657 | Claude 托管智能体进入贝德罗克，企业落地变在哪

- 音频文件：`/Users/wangyc/Desktop/projects/claude-fm/content/claude/blog/audio/2026-12-02-Claude Managed Agents for Amazon Bedrock is now available in public preview.mp3`
- 时长：24 分 19 秒

## Shownotes（复制到小宇宙）

Claude Managed Agents for Amazon Bedrock 开放公共预览，重点不只是让智能体运行起来，而是让长时间、多系统的任务进入企业熟悉的 AWS 治理边界。本期拆解托管运行机制、工具权限、数据处理责任与部署选择，并讨论工程团队应该如何设计试点、审批和成本评估。

本期要点：
- 托管智能体解决的不只是模型调用，还有工具调用、上下文处理与重试
- 数据留在 AWS，与工具运行在自己的 AWS 账户，是两个需要分别理解的边界
- 每个会话一个容器，配合 S3、AgentCore Gateway 和 IAM 接入现有系统
- 长任务真正的难点，是跨系统执行、人工审批和中断后恢复
- 两种 AWS 接入路径的关键区别：谁运营服务、谁处理数据
- 如何选择低风险试点，并评估准确率、总成本和审计完整性

---

原文：Claude Managed Agents for Amazon Bedrock is now available in public preview
链接：https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock
发表时间：2026-12-02
本期解读由模型（gpt-6.1-sol）生成，音频由 edge-tts 合成。
