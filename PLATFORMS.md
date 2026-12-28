# STILLNESS — AI platform integration guide

[Home](./README.md) · [Download SKILL.md](./SKILL.md) · [中文说明](./README.zh-CN.md)

## Before you start

STILLNESS consists of a portable instruction file and a remote MCP service. These are separate: importing a Skill does not automatically install a connector, authorize an account or grant microphone access.

Use your own official account. Never paste your password, verification code, API or OAuth token into an AI conversation.

| Parameter | Official value |
| --- | --- |
| Service | STILLNESS / 静界 |
| Website | https://realm.dcool.com/ |
| MCP server | https://realm.dcool.com/mcp |
| Transport | Streamable HTTP |
| OAuth | Authorization code + PKCE S256 |
| Client registration | Dynamic client registration when supported |
| Protected resource metadata | https://realm.dcool.com/.well-known/oauth-protected-resource/mcp |
| Authorization metadata | https://realm.dcool.com/.well-known/oauth-authorization-server |
| Status | https://realm.dcool.com/api/v3/status |
| Revoke/manage grants | https://realm.dcool.com/auth/connections |

Do not change the official server URL, use an SSE-only endpoint, use a public shared token, or disable authentication.

## Installation routes

The following are integration paths, not claims of approved listings or successful end-to-end tests. Available features depend on account, region, plan, client and release. Consult your host's current official documentation.

| Target | Import Skill | Connect remote MCP | If unsupported |
| --- | --- | --- | --- |
| ChatGPT | Skills where offered, or custom instruction file | Custom MCP connections where available; authorize in the official flow | Open STILLNESS web |
| Claude | Agent Skills where offered | Supported remote MCP connector | Web |
| Gemini | Skills where available, or a compatible CLI host | Gemini CLI or another supporting remote MCP host with OAuth | Web |
| Kimi | Skills or compatible plugin builder | Host-supported custom HTTP MCP and OAuth | Web |
| Doubao | Compatible developer/plugin environment | Remote MCP configuration if available; platform review may be required | Web |
| DeepSeek | Instruction file or Agent Skills-compatible client | MCP-capable host or developer tool-calling adapter | Web |
| OpenClaw | Put SKILL.md into the skill directory configured by your host | Configure its supported MCP connector/bridge; base model must support tool calling | Web |

### 1. ChatGPT and Claude
1. Download the raw [SKILL.md](./SKILL.md) or the release archive.
2. Import the Skill where supported. If the import expects a folder, put the unchanged file in a folder named `stillness`.
3. In the host's remote connector/MCP settings, add the official MCP URL with Streamable HTTP. Complete OAuth in the official browser flow.
4. Ask the assistant to discover the available tools. Confirm it can read the live catalog and clearly report errors.

### 2. Gemini
- The ordinary chat experience and CLI may have different capabilities. Adding a Skill alone does not establish MCP access.
- A CLI host that supports HTTP MCP may expose an MCP-add command; verify installed version syntax. Official reference: [Gemini CLI MCP](https://geminicli.com/docs/tools/mcp-server/).
- Import the canonical Skill into the configured skills directory; authorize and discover tools using that host.

### 3. Kimi and Doubao
- Use the respective supported Skills/developer/plugin interface; keep the canonical SKILL.md intact.
- For developer integration, map the ten actual remote tools and scopes; follow platform review and OAuth requirements. Never share a privileged developer token with end users.
- [Kimi plugins and skills](https://www.kimi.com/help/plugins-and-skills/overview) · [Doubao developer platform](https://open.doubao.com/).

### 4. DeepSeek and OpenClaw
If the model API does not directly act as an MCP client, the agent host must implement tool discovery, routing, OAuth and error handling. DeepSeek tool-calling example documentation: [Tool Calls](https://api-docs.deepseek.com/zh-cn/guides/tool_calls/). Do not assume every base model supports tools. Import the Skill into the host; provide the remote endpoint and authorization mechanism configured by that host.

## Generic configuration (illustrative, not a universal schema)

```json
{
  "name": "stillness",
  "url": "https://realm.dcool.com/mcp",
  "transport": "streamable-http",
  "authorization": "oauth-pkce"
}
```

Use the actual schema of your client. The snippet contains no credential and cannot bypass OAuth.

## Live validation checklist

- [ ] The host performs protocol initialization and discovers actual tools.
- [ ] OAuth login succeeds with the user's own account and limited consent.
- [ ] Catalog reads return actual tradition, avatar, cushion and scripture choices.
- [ ] Preview/demo only does not create a session.
- [ ] Explicit start creates one real session URL, with idempotent requestId reuse on retries.
- [ ] User opens the web session, chooses microphone/manual/silent mode and completes it personally.
- [ ] Authorized result/history return actual saved records and timezone; a missing grant is not a zero count.
- [ ] Content request is sent only after confirmation and remains pending review.
- [ ] Revoked or expired permission is handled without bypassing.
- [ ] No raw audio, secret, private history or account detail appears in public logs or issues.

## Copy-and-paste prompt

```text
Please use the STILLNESS Agent Skill at
https://github.com/hanklee1982/stillness-skill

The official remote MCP server is https://realm.dcool.com/mcp
Use Streamable HTTP and the host's official OAuth flow if supported.
Discover the real tools and follow SKILL.md.
If you cannot connect, explain the limitation and direct me to
https://realm.dcool.com/ rather than inventing records.
I'd like to learn a scripture and start my own practice when ready.
```

## Troubleshooting

A browser opening /mcp directly may return an authentication or method error; that is not an ordinary web page. Email delivery may depend on live service settings. If microphone permission is denied, choose manual or silent mode. If saved history is unavailable, check account, consent, actual completion and scope. No platform-specific verification has been claimed by this guide.
