# v4.1.2 稳定化补丁说明

## 为什么做这次补丁

v4.1.1 的能力模块大体完整，但模块化之后存在“文件存在但没有被宿主/助手实际读取”的调度风险；另外，VFX 复杂度预算与摄影机优先同框原则的拆镜措辞存在歧义。人物移动的距离—路径—速度—时间也缺少统一校验链。此次不是扩充新专业能力，而是修复调度和裁决机制。

## 修改内容
- 新增 `references/director-orchestration-and-conflict-resolution.md`。
- 更新 `SKILL.md`、`QUICK_START.md`、`README.md` 和 `model-adaptation-and-compilation-workflow.md`。
- 统一 `universal-vfx-design-system.md` 与 `vfx-and-natural-motion-workflow.md` 的复杂度/拆镜措辞。
- 更新 `CHANGELOG.md`、`VERSION_AUDIT.md`、`manifest.json` 和回归测试。

## 不变内容
- 未删除或替换 v4.1.1 的任何文件。
- 不改写打斗、手诀、左右手/道具物理、情绪表演、法相/VFX、连续性和提示词原稿保留专项的专业核心内容。
- CPS 完整视频/单镜头结构不变。

## 验证
- T01–T23 保留；新增 T24–T29。
- 验证 manifest 文件列表与实际目录一致、所有本地 Markdown 链接存在、ZIP CRC 完整。
- 运行规则一致性检查，确认复杂度阈值只作为预警。
- 本次不包含真实视频模型生成测试；导演助手规则通过不代表生成模型一定服从。

## 版本治理
这是一次调度机制与规则优先级的集中修复。后续单条视频失败先做项目级最小修复并记录；只有跨项目重复出现、根因已确认的通用缺陷才进入下一次集中版本升级。
