<div align="center">

# STILLNESS 静界

### Many Faiths. One Space for Stillness.

A multi-faith digital sanctuary for scripture learning, chanting, meditation and mindful practice, accessible through AI assistants and the web.

**[Enter STILLNESS](https://realm.dcool.com/) · [Get the AI Skill](./SKILL.md) · [中文版](./README.zh-CN.md) · [Traditional Chinese](./README.zh-TW.md) · [Other languages](./LANGUAGES.md)**

`Agent Skills` · `Remote MCP` · `OAuth` · `Multi-faith`

</div>

---

## A moment of stillness, wherever you are

STILLNESS makes it possible to create a voluntary, personal spiritual practice space without requiring a particular belief. Choose a visual avatar, a cultural theme, a cushion, and a scripture; hear a learning demonstration, recite at your own pace, or sit in silence. Your practice is yours.

| Choose your space | Practice in your own way |
| --- | --- |
| Taoism · Buddhism · Christianity | Scripture reading and guided learning |
| Islam · Hinduism · Tibetan Buddhism | Voice-based or manual recitation counting |
| Two avatar styles and six cushion choices | Silent meditation and optional synchronized history |

The themes are cultural illustrations, not claims about religious identity or authority. Scripture samples, translations and romanizations may require review. Recorded demonstrations are distinguished from device-generated reading aids.

## Product preview

<table>
  <tr>
    <td width="50%"><img src="https://github.com/user-attachments/assets/cfa71ea3-932d-4c0e-a728-b59ec1bca52c" alt="STILLNESS web practice preparation, Tibetan Buddhist theme with scripture and demo controls" width="100%"/></td>
    <td width="50%"><img src="https://github.com/user-attachments/assets/244aa48b-867e-4ec8-814e-46b2e8cada43" alt="STILLNESS scripture selection showing the Padmasambhava mantra and recorded learning controls" width="100%"/></td>
  </tr>
  <tr><td>Choose a personal practice space</td><td>Select a scripture and listen to a learning demonstration</td></tr>
</table>

Actual web product screenshots (Chinese interface shown). The user prepares a session and then practices personally. No personal practice history is shown.

## Get started in 3 steps

### 1. Use the web app — no AI installation required

Open **[realm.dcool.com](https://realm.dcool.com/)** and log in with your own account when registration is available. Choose a tradition, avatar, cushion and scripture, then select voice, manual or silent meditation mode.

- Voice mode detects valid sound segments and pauses, not the words or correctness of your recitation. Background audio can affect counts.
- Manual mode lets you confirm each completed recitation yourself.
- Silent meditation tracks time only.
- Save or sync records only when you choose. Do not share your email verification code or password.

### 2. Install in your AI assistant

Download [SKILL.md](./SKILL.md) (use Raw or Download raw file on GitHub). Import it as an Agent Skill if your host supports that format; otherwise copy the instructions into a supported custom instruction field.

Then connect the official remote MCP server, on a host that supports it:

| Setting | Value |
| --- | --- |
| Display name | STILLNESS |
| Remote MCP URL | `https://realm.dcool.com/mcp` |
| Transport | Streamable HTTP |
| Authorization | OAuth authorization code + PKCE S256 |
| Dynamic client registration | DCR, if supported by the host |

Authorize only the required scopes through the official service. **A downloaded Skill is not an authenticated MCP connection.** Some AI hosts only support prompts, while others require developer setup or platform review. See [Platform connection guide](./PLATFORMS.md).

### 3. Say what you would like to do

> Enter STILLNESS. I would like to learn the Padmasambhava mantra, choose a Tibetan Buddhist practice space and listen to the demonstration before beginning.

For an authorized MCP connection, confirm your choices and open the real session link returned by the server. The web app handles microphone permission, actual counting and completion. Ask your assistant to retrieve your real saved record after you finish; it must not invent counts.

## Architecture

```mermaid
flowchart TD
  A[AI assistants with Agent Skill] --> B[Official remote MCP]
  B --> C[Authorized catalog and practice tools]
  C --> D[STILLNESS web practice space]
  D --> E[Optional saved practice history]
  F[Direct web users] --> D
```

The same backend serves the available AI entry points and the web. No server source, database, private credentials or users' data is distributed in this repository.

## What the AI Skill can do

- Discover current traditions, avatars, cushions, scriptures and learning demonstrations.
- Create a practice session after the user confirms their selection.
- Retrieve real completed practice results and authorized history.
- Submit a request to add a new scripture or tradition for review.

Tool names, permission scopes and input fields are documented in [SKILL.md](./SKILL.md). Runtime discovery is authoritative.

## Global community

Start in your language. The assistant should respond in your chosen language, but website translations and verified scripture texts vary by version and tradition.

- [简体中文](./README.zh-CN.md) — complete original guide
- [繁體中文](./README.zh-TW.md) — introductory guide
- [日本語 · 한국어 · हिन्दी · ไทย · العربية · Español · Français · Deutsch](./LANGUAGES.md) — multilingual quick starts

Help improve accessibility, translations, cultural accuracy and installation documentation. See [Community & security](./COMMUNITY.md), or open an [Issue](https://github.com/hanklee1982/stillness-skill/issues). Do not post personal information, account credentials or practice records in public issues.

## Releases and trust

[GitHub Releases](https://github.com/hanklee1982/stillness-skill/releases) · [Changelog](./CHANGELOG.md) · [Service status](https://realm.dcool.com/api/v3/status) · [Manage permissions](https://realm.dcool.com/auth/connections)

The Skill and documentation are publicly viewable. A redistribution license has not yet been selected. This project is not a medical service or a religious authority. Platform approvals and compatibility remain host-specific; no universal marketplace listing is claimed.

**STILLNESS — technology connects us to the world; practice brings us back to ourselves.**
