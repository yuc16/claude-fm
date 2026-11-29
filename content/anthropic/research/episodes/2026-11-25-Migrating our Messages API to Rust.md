# EP641 | 从派森到 Rust，怎样让线上系统验证自己的重写

- 音频文件：`/Users/wangyc/Desktop/projects/claude-fm/content/anthropic/research/audio/2026-11-25-Migrating our Messages API to Rust.mp3`
- 时长：25 分 14 秒

## Shownotes（复制到小宇宙）

Claude 用大约一周写出了 Messages API 核心请求路径的第一版，但迁移最难的部分不是写代码，而是证明新服务接得住真实流量。Anthropic 把旧生产系统变成了对照基准，在不读取客户请求和回复正文的前提下找出差异，最终将每次请求的 CPU 用量降低约七成，首个 token 的中位等待时间缩短约两成。

**本期要点**
- 局部改用 Rust 已经省下了 CPU，为什么团队仍然决定重写？
- 测试通过率约九成八，真实流量上的输入却只有约四分之一匹配
- 模型只跑一次，如何同时验证模型调用前后的两套服务
- 不看客户正文，如何用检查点和差异指纹找到问题
- 沙箱内环、生产外环和记忆环怎样配合，人工又该在哪里把关

---

原文：Migrating our Messages API to Rust
链接：https://www.anthropic.com/research/migrating-api-to-rust
发表时间：2026-11-25
本期解读由模型（gpt-6.2-sol）生成，音频由 edge-tts 合成。
