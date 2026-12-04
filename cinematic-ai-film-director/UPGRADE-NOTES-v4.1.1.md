# v4.1.1 补丁说明与验证边界

## 修改目的
修复已有导演稿在重新编译时被错误概括、逐镜头执行信息丢失的问题。

## 实际修改
- 新增 `references/prompt-preservation-and-compilation-workflow.md`。
- 更新 `SKILL.md`、`references/prompt-generation-and-delivery.md`、`references/preflight-diagnosis-and-repair-workflow.md`、`templates/complete-video-prompt.md`。
- 新增 T19–T23，其中 T22 为《亭中相逢》15秒回归用例。
- 更新 README、QUICK_START、CHANGELOG、VERSION_AUDIT 和 manifest。
- 未删除 v4.1.0 的任何既有文件或专项能力。

## 静态验证
- manifest 声明文件全部存在。
- 内部 Markdown 相对链接通过路径检查。
- 新流程关键词与 T19–T23 存在性检查通过。
- ZIP CRC 完整性检查通过。

## 尚未验证的事项
- 尚未在具体视频生成模型上实测《亭中相逢》成片执行效果。
- 本补丁验证的是导演助手的编译流程与静态规则，不保证视频生成模型逐条服从提示词。
- 上一版缩短稿的完整正文未能从当前可用记录中恢复，因此没有伪造逐句差异表；本补丁以用户本轮提供的12章节原稿作为正式基准，并新增对应回归测试。
