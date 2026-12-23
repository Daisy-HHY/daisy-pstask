# daisy-pstask

一个中文 Agent Skill，帮编码助手在多项目、多副本的环境中判断三件事。**这次要交付什么？允许做到哪一步？什么证据能证明做对了？**

例如你刚改完页面文案，检查脚本也通过了。若脚本只检查旧的 `dist` 目录，助手还需要核对产物来自哪次构建，以及目标页面是否出现新文案。没有当前页面的证据，就把这一步标为未验证。

## 什么时候用

| 你可以这样说 | 助手会怎么做 |
| --- | --- |
| “给导出页加一个选项，先出方案。” | 追踪页面字段、接口、字典和模板。列出影响与验收方式，等方案获批。 |
| “接口偶尔返回空值，修好后自动回归。” | 复用已有日志和请求，找到数据首次出错的位置。修复后重放失败样例和正常对照。 |
| “上次那个方案到哪一步了？” | 用方案、当前差异和验证记录核对进度，报告完成项、剩余项和阻塞。 |
| “只检查待提交代码。” | 报告问题位置、触发条件、影响和建议，保留现有工作区与暂存区。 |

普通问答和单处文案修改可以直接处理。已有项目专用 Skill 时，优先沿用它的流程。

## 安装

克隆仓库，或下载仓库压缩包并解压。

```sh
git clone https://github.com/Daisy-HHY/daisy-pstask.git
```

1. 找到 [skills/daisy-pstask](skills/daisy-pstask/) 目录，把整个目录放到你的 Agent 支持的技能目录下。保留里面的 `references`。
2. 使用共享技能目录时，最终入口应为 `~/.agents/skills/daisy-pstask/SKILL.md`。已有同名技能时先比较差异，避免覆盖个人改动或重复安装。
3. 在新会话中确认技能列表出现 `daisy-pstask`，再试下面的只读示例。

```text
使用 daisy-pstask。只检查当前项目的验证命令能证明什么。
只读现有脚本，不执行验证命令，不修改文件。按“已覆盖 / 未覆盖 / 建议补查”回答。
```

技能本体是四份 Markdown，无需安装运行时依赖。若你已有 `~/.agents/AGENT.md`，可沿用其中的个人约定。没有这份文件也能使用。

## 工作流程

[SKILL.md](skills/daisy-pstask/SKILL.md) 负责判断任务范围。需要细节时再读对应文件。

| 文件 | 适用任务 | 关键判断 |
| --- | --- | --- |
| [change.md](skills/daisy-pstask/references/change.md) | 方案、开发、排障、重构 | 改的是哪个副本？能否稳定复现？ |
| [verify.md](skills/daisy-pstask/references/verify.md) | 后端、页面、文件、事件、模型评测 | 测到了哪个版本？哪些结论还缺证据？ |
| [delivery.md](skills/daisy-pstask/references/delivery.md) | 续做、审查、提交、复盘、清理 | 哪些动作已获授权？什么内容必须保留？ |

### 两个容易误解的边界

- **“准备提交”** 在 Daisy 已明确采用的个人规则中允许有条件地做一次本地中文提交。其他环境需要明确提交授权。推送、开 PR 和发布分别确认。
- **界面验证** 可以使用内置浏览器和内置工具。保留用户桌面的鼠标、键盘和窗口焦点。命令行和文件操作按任务授权执行。

## 验收与来源

升级或调整规则后，可以用 [16 个验收场景](tests/scenarios.md) 检查助手会采取的动作和停止位置。

设计灵感来自 Lauren Tan（[@poteto](https://github.com/poteto)）的 [pstack](https://github.com/cursor/plugins/tree/main/pstack) 与[原帖](https://x.com/poteto/status/2094457600259842065)。本仓库将常用流程整理成一个入口和三份按需阅读的参考，保留 Daisy 的协作习惯。详见[第三方来源](THIRD_PARTY_NOTICES.md)。
