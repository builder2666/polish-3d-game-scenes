# 3D 游戏场景质感修复 · Polish 3D Game Scenes

![Blender 4.1.1 / Cycles，同机位实渲对照：从均匀补光、材质高光趋同，到窗光主导、木陶金属反射可辨](docs/3d-scene-before-after.jpg)

说一句「画面像廉价手游」就可以开始。这个 Skill 会看实际场景，把反馈转成可以查证的技术美术问题；找到原因后，直接修改关卡、材质或渲染代码，并用实际画面对照。新建场景时沿用你指定的制作工具，检查生成物能否用于实际项目。保留写实、卡通或低多边形等原有风格。

**English:** Turn feedback such as “looks too plastic”, “flat lighting” or “make this 3D scene look more cinematic” into testable art direction. The agent inspects the scene, applies targeted edits or works in your chosen generation pipeline, and compares the results in context.

## 安装

将整个 [`polish-3d-game-scenes`](polish-3d-game-scenes/SKILL.md) 文件夹放进客户端的 Skill 根目录，保留里面的 `SKILL.md`、`references/` 和 `agents/`。每个客户端只保留一份供扫描；如果已有旧 `anti-cheap-3d-look`，可以把它移出扫描目录备份。然后启动新会话。

| 客户端 | 放置位置 | 验证范围 |
| --- | --- | --- |
| Codex | 项目级 `.agents/skills/`；全局可用 `~/.agents/skills/`。 | 已在 Codex 验证可发现；[Codex Skills 文档](https://developers.openai.com/codex/skills/) |
| Antigravity | 已验证的安装路径为 `~/.gemini/config/skills/`；其他版本先核对客户端实际扫描位置。 | 已在 `agy` 命令列表中验证可发现 |
| Claude Code | 项目级 `.claude/skills/` 或用户级 `~/.claude/skills/`。 | 依据 [Claude Code Skills 文档](https://code.claude.com/docs/en/skills)，未做本机运行验证 |

在 Codex 里可以显式用 `$polish-3d-game-scenes`。支持斜杠技能的客户端可在命令选择器里查找 `/polish-3d-game-scenes`。中英触发描述均可参与自动选择；客户端能发现 Skill 并不代表每句自然语言都会触发。

## 可以怎么说

| 玩家输入 | 可以期待的动作与结果 |
| --- | --- |
| 「这间卡通木屋像廉价手游，桌上的东西都像塑料，直接修。」 | 固定机位和曝光，先查贴图读法与反射，再让木、陶釉、裸金属在同一盏灯下呈现不同的高光，渲染对比。 |
| “The lighting looks flat and the windows bloom into the walls. Keep the gameplay camera.” | 关闭 Bloom 做对照，分别验证曝光、窗光和填充光。回到玩法机位，确认窗框仍清楚、重要路径仍可读。 |
| 「用现有工具生成一个手绘风小摊，放进关卡后别像贴上去的。」 | 保留色板和镜头；按预算设置面数、需要时做去光照，检查 UV、尺度和轴心，再进实际引擎看接触和受光。 |

## 示例与范围

首图是 Blender 4.1.1 / Cycles 的独立工作台示例，固定了相机和画幅。它展示了调整布光与材质后的合成结果；[泛光三联对照](docs/3d-scene-glare-check.jpg)另展示关闭泛光与限制泛光的区别。这些图是示例实渲，未覆盖各引擎与目标设备的性能。执行参考覆盖 Unreal、Unity、Godot、Three.js / R3F、Babylon.js 和 Blender；功能以当前项目的版本、渲染管线和平台为准。只有截图时可以先诊断，原关卡改动需要可编辑项目。

本仓库尚未声明开源许可证。
