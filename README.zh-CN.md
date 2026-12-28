# 静界 STILLNESS · 通用 AI Skill

**静下心，回到自己。**  
一个面向多信仰、自愿修行的线上禅修馆。把各大模型作为交互入口，由静界自己的 Web 与 MCP 服务完成经文选择、声音起止计数及自愿同步的修行记录。

- 官方网站：[realm.dcool.com](https://realm.dcool.com/)
- Skill：[SKILL.md](./SKILL.md)（通用 Agent Skills 格式，中文说明，V1.0）
- MCP 服务：`https://realm.dcool.com/mcp`（静界 V3.0）
- 适用：ChatGPT、Kimi、豆包、Gemini、Claude、OpenClaw 及支持工具调用的其他 AI 客户端。

> **注意：** 下载或导入 Skill 不等于已连接 MCP。用户必须在对应平台完成官方 OAuth 授权。平台的接入能力、发布审核及客户端兼容性需分别验证；本仓库不是各平台已上架插件，也不包含静界服务端源码和私密凭据。

## 一、普通用户如何使用

### 方式 A：最快体验（无需安装任何技能）

1. 打开 [静界官方网站](https://realm.dcool.com/)。
2. 使用自己的邮箱登录（验证码应只在静界官方登录页面输入）。
3. 选择修行替身、服装对应的教派、坐垫和经文。
4. 如需学习，播放官方提供的经文原声示范；未收录真实录音的经文可能仅有设备朗读辅助。
5. 选择声音、手动或静坐模式，开始修行。声音模式需要你本人允许浏览器麦克风权限；不做语音转文字或经文正确性判定。
6. 停下来结束，确认本次实际结果；自愿开启云同步后，才可通过同一账户跨端查询。

声音模式以声音有效声段和约 1.6 秒停顿为计数依据，不依赖识别咒语发音。持续或外放的声音可能干扰计数；建议耳机或安静环境。若麦克风不可用，可选手动确认一遍。静坐只记录时长，不增加诵经遍数。

### 方式 B：在支持 Agent Skills 的 AI 平台安装

1. 打开仓库中的 [SKILL.md](./SKILL.md)，点击 GitHub 的 Raw 下载或复制文件全部内容（文件名保持 SKILL.md）。
2. 在目标平台的 Skills / 技能 / 插件设置中导入该文件；对于只提供自定义指令的平台，将正文作为指令粘贴。
3. 若支持远程 MCP，添加下述官方 MCP 地址，完成 OAuth 登录和授权；如只支持技能而没有工具连接，AI 只能说明流程并提供官网入口。
4. 在聊天里说：**“进入静界，我想学习莲师心咒。”**
5. 需要实际修行时，明确选择教派、男女替身、坐垫和经文，确认开始。AI 将创建真实会话并给出静界网页的会话链接；请打开链接、本人操作网页完成修行。
6. 修行完成后，可询问“帮我查看今天的诵经遍数和累计记录”，AI 在你明确授权的情况下读取真实已保存记录。

## 二、各大模型接入

| 平台 | 安装技能 | 实际 MCP 连接 |
| --- | --- | --- |
| ChatGPT | 在技能库安装或导入 SKILL.md | 在支持自定义 MCP 的账户与客户端中创建连接，完成 OAuth |
| Kimi | Skills 或 Kimi Work 导入文件；也可尝试 Plugin Builder 导入公开仓库或构建自定义插件 | 配置远程 HTTP MCP 并授权，具体入口视版本而定 |
| 豆包 | 豆包开放平台创建标准 Plugin，将 SKILL.md 放在 skills/stillness/ | 配置 MCP 地址、动态注册与 OAuth；公开发布须完成平台审核 |
| Gemini | Gemini 网页 Skills 创建/上传 SKILL.md | Gemini CLI 支持 HTTP MCP；普通网页端仅导入技能不自动获得 MCP 权限 |
| DeepSeek | 将 SKILL.md 作为系统指令，或使用支持 Agent Skills 的宿主 | 通过支持 MCP 的客户端或自行开发 API Tool Calls 到 MCP 的适配层 |
| Claude | 通过支持 Agent Skills 的客户端导入 | 在支持自定义远程 MCP 的客户端添加连接并授权 |
| OpenClaw | 将 SKILL.md 放入客户端所使用的技能目录 | 通过已支持的 MCP 客户端/桥接器接入，注意底层模型须支持工具调用 |

### 关键连接参数

| 参数 | 值 |
| --- | --- |
| 名称 | Stillness / 静界 |
| MCP URL | https://realm.dcool.com/mcp |
| 传输 | Streamable HTTP（不是 SSE endpoint） |
| 认证 | OAuth authorization code + PKCE S256 |
| 动态客户端注册 | DCR |
| 资源元数据 | https://realm.dcool.com/.well-known/oauth-protected-resource/mcp |
| 授权元数据 | https://realm.dcool.com/.well-known/oauth-authorization-server |
| 用户管理授权 | https://realm.dcool.com/auth/connections |

配置文件格式按各宿主而异。以 Gemini CLI 为例：

```bash
gemini mcp add --transport http stillness https://realm.dcool.com/mcp
gemini mcp list
```

然后把 SKILL.md 放入 `~/.gemini/skills/stillness/SKILL.md`，在交互中使用技能列表/刷新命令，按客户端提示进行 OAuth 授权。不要在配置文件填写管理员密码、SMTP 凭据或共享 Bearer Token。

平台官方文档（界面及能力会更新）：

- [Kimi 插件与技能](https://www.kimi.com/help/plugins-and-skills/overview)
- [豆包开放平台](https://open.doubao.com/)
- [Gemini Skills](https://support.google.com/gemini/answer/17094296)
- [Gemini CLI MCP](https://geminicli.com/docs/tools/mcp-server/)
- [DeepSeek Tool Calls](https://api-docs.deepseek.com/zh-cn/guides/tool_calls/)

## 三、可直接复制给其他大模型的指令

```text
请读取并安装这个公开仓库中的静界 STILLNESS 通用 SKILL.md：
https://github.com/hanklee1982/stillness-skill

官方 MCP：https://realm.dcool.com/mcp
传输：Streamable HTTP；OAuth + PKCE S256，支持 DCR。

如果当前平台有自定义 MCP 功能，请按官方机制完成用户授权，并发现真实工具。
严格遵循 SKILL.md 的交互、隐私、声段计数和真实数据规则。
如无法连接 MCP，请明确说明，提供静界官方网站 https://realm.dcool.com/ 作为替代，
不要模拟登录、伪造场次或诵读记录。用户可说“进入静界，我想学习莲师心咒”。
```

## 四、服务端工具

| 工具 | 作用 | 所需权限 |
| --- | --- | --- |
| get_faiths | 教派与服装 | catalog.read |
| get_avatars | 男女修行替身 | catalog.read |
| get_cushions | 坐垫 | catalog.read |
| get_scriptures | 教派对应经文 | catalog.read |
| get_demo_audio | 真实示范或标明设备朗读 | catalog.read |
| create_practice_session | 用户确认后创建网页修行会话 | practice.create |
| get_practice_result | 获取本人真实修行结果 | practice.read |
| get_practice_history | 查询本人已同步记录 | practice.read |
| submit_content_request | 用户确认后申请新增教派或经文 | request.create |
| get_content_requests | 查询本人申请状态 | request.read |

具体字段及异常处理见 [SKILL.md](./SKILL.md)。授权页面可以自主选择权限；不得擅自扩大授权。读取历史须用户明确要求，申请内容须用户确认。

## 五、常见问题

- **上传技能后无法调用工具？** 先确认平台提供自定义远程 MCP，再完成 OAuth；Skill 本身是工作流程，不是后端或连接器。
- **直接在浏览器打开 /mcp 显示 401 或 405？** 属于可能的正常响应；MCP 不是普通网页，需要符合协议的客户端及认证令牌。
- **邮箱验证码无法收到？** 检查 [服务状态](https://realm.dcool.com/api/v3/status)。`emailOtp=true` 仅表示发件配置启用，不保证实际投递；检查垃圾邮件，必要时联系运营方。不要把验证码发给 AI。
- **念完却没计数？** 检查浏览器麦克风授权，避免示范/鼓点外放干扰，确保有有效声段和停顿，或切换手动模式。AI 不能补记、猜测或代替诵读。
- **历史为零或查不到？** 确认使用同一个静界账户、实际完成并保存、自愿开启云同步，并授权 practice.read。未授权或接口失败不等于零。
- **想停止 AI 访问？** 前往 [授权管理](https://realm.dcool.com/auth/connections) 撤销连接；未经同意的本机记录不应上传。
- **是否已在所有大模型商店上线？** 未全部上线。本仓库提供通用 Skill 与连接说明，各平台的安装、认证、功能测试、审核及发布需分别完成。

## 六、隐私及发布说明

本仓库对外公开的是 Skill 和使用文档，不含服务端源码、数据库、邮箱授权码、API 密钥、用户个人修行数据或原始声音。声段检测由静界网页在用户许可后执行；云端记录仅在用户同意、真实完成后提交。尊重不同信仰，不以宗教选择进行未授权商业画像，不声称具有医疗或超自然效果。

本项目当前发布的是公开可查看的技能和文档，尚未指定开源许可证；使用网站和接口须遵循服务端的授权规则。反馈可通过本仓库 Issues 提交，不要上传个人账户、邮箱验证码或其他敏感信息。
