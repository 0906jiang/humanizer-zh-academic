# Humanizer ZH Academic

这是基于 [redbaronyyyyy-eng/humanizer-zh-academic](https://github.com/redbaronyyyyy-eng/humanizer-zh-academic) 改写的中文学术文本编辑 Skill，适配腾讯 WorkBuddy、豆包工作及兼容 `SKILL.md` 格式的 Agent。

## 功能

- 识别学术文本中模板化、空泛和重复的表达。
- 在保留原论点、事实、数据、引用的基础上改善清晰度与语句自然度。
- 可按要求提供修改建议或直接给出改稿。
- 不补造作者经历、研究过程、数据、文献或观点。

本项目面向文本编辑质量，不承诺降低任何 AIGC 检测分数，也不保证通过学校、期刊或第三方检测。请按所在机构规定使用 AI，并由作者核对最终文本。

## 安装与调用

在 WorkBuddy 5.13.1 中，打开「专家·技能·连接器」→「技能」→「添加技能」→「上传技能」。上传包含 `SKILL.md` 的技能文件夹，或点击「选择 ZIP 文件」上传技能包。WorkBuddy 的导入窗口要求 ZIP 或文件夹中包含 `SKILL.md`，且该文件顶部包含 YAML 格式的技能名称与描述。

技能 ID 为 `humanizer-zh-academic-workbuddy`。导入后可在新任务中尝试输入 `/humanizer-zh-academic-workbuddy` 调用，也可以直接要求润色中文学术文本。

## 来源与许可证

这是上游项目的非官方修改版，保留上游 MIT 许可证及版权声明。修改内容包括 WorkBuddy 适配描述、编辑目标和安装说明。上游项目的 AIGC 检测数据不代表本修改版的效果。

上游作者：`redbaronyyyyy-eng`  
上游仓库：[humanizer-zh-academic](https://github.com/redbaronyyyyy-eng/humanizer-zh-academic)

本项目按 MIT 许可证发布。再发布或修改时请保留 `LICENSE` 文件及上游版权声明，并注明改动来源。
