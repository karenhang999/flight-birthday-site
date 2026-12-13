# Flight Birthday Site · 飞行生日网站 Skill

一个从私人飞行生日网站提炼出来的 Codex Skill。它帮助你制作这样的网页体验。

**私人登机口 → 波音 737 驾驶舱 → 起飞穿云 → 飞越真实地标 → 降落 → 生日数字与逐字祝福 → 30 秒烟花和 737 终章。** 也可以加入卫星地球、三语播报、探索路线和城市旅行日记。

## 在 Codex 使用

下载或克隆这个仓库，把整个 `flight-birthday-site` 目录放在你准备构建网站的项目下，路径为 `.agents/skills/flight-birthday-site/`。确保该目录的第一层包含 `SKILL.md` 和两份参考文件。打开该项目后，在 Codex 输入：

> 用 `$flight-birthday-site` 为 Alex 制作一个 30 岁的飞行生日网站。登录后从 737 驾驶舱起飞，飞过伦敦大本钟再降落到祝福页。需要手机端、可选的旅行日记、本地预览和发布说明。

[Codex Skills 文档](https://learn.chatgpt.com/docs/build-skills?translationFallback=zh-Hans)

| 文件 | 内容 |
| --- | --- |
| [SKILL.md](SKILL.md) | 触发条件、用户旅程、实施与验收顺序 |
| [FLIGHT-AND-BIRTHDAY.md](FLIGHT-AND-BIRTHDAY.md) | 驾驶舱时间轴、第一视角取景、飞机烟花、逐字祝福与混音 |
| [TRAVEL-AND-DEPLOY.md](TRAVEL-AND-DEPLOY.md) | 卫星地球、城市日记、三语广播、密码与发布 |

本仓库包含可复用的工作流程和技术参考。使用时可在现有项目中改造，或让 Codex 创建新项目。图像、音乐与地理数据由各自的授权条款管理。Skill 文档以 [MIT](LICENSE) 发布。
