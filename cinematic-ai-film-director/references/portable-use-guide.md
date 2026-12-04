# 跨聊天模型使用说明

本文件用于没有 Skill 自动安装功能的聊天模型/平台。

## 方法一：上传整个 ZIP

上传 `cinematic-ai-action-director-v2.6.0.zip`，再发送 `QUICK_START.md` 的内容。请模型先读取 `SKILL.md`，需要专项细节时再读取对应 references。

## 方法二：只上传核心文件

优先上传 `SKILL.md`。复杂任务再补充：
- `references/prompt-generation-and-delivery.md`：提示词编译与直接交付；
- `references/camera-motion-and-continuity.md`：机位、运镜、遮挡、视差和连续性；
- `references/model-adaptation-guide.md`：模型与平台适配；
- `references/universal-vfx-design-system.md`：通用特效设计；
- `references/hit-response-and-damage-continuity.md`：命中与伤势；
- `references/divine-manifestation-and-colossal-weapon.md`：法相和巨型实体；
- `references/hand-seal-and-spell-choreography.md`：手诀和施法；
- `references/temporal-transformation-and-aging.md`：时间变化和人物衰老。

## 推荐启动语

“请读取这套 Skill。它的唯一核心任务是把我的创意和参考素材转化成可以直接交给 AI 视频模型生成的完整提示词。先理解我的目标，再完成必要的导演设计、动作/镜头/特效安排、连续性检查和模型适配。不要把它变成影视制作管理流程；简单任务直接给提示词，复杂任务才使用分镜或状态表。用户明确要求完整提示词时，最终必须给出独立、完整、可复制的主版本。”

## 边界

模型能读取 Markdown 不代表平台一定支持自动安装 Skill；不同视频生成器的输入模式和能力也不同。Skill 提高提示词设计质量，不保证视频模型完全服从或一次成功。
