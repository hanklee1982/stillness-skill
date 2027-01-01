---
name: stillness
description: "STILLNESS (静界) is a multi-faith digital sanctuary. Use when the user explicitly requests scripture learning, chanting, meditation, choosing a faith theme, avatar, cushion, demonstration audio, personal practice history, or suggesting scriptures/traditions. Use authorized official MCP tools for real work, otherwise guide to the web app. 多信仰线上禅修、诵经持咒、静坐、修行记录、经文或教派申请。Never fabricate counts, identities or records."
---

# STILLNESS | Global Agent Skill 1.2.0

## 1. Connection and identity

Official Web: https://realm.dcool.com/
Official MCP: https://realm.dcool.com/mcp
Transport: Streamable HTTP; OAuth authorization code + PKCE S256; dynamic client registration supported.
Protected resource discovery: https://realm.dcool.com/.well-known/oauth-protected-resource/mcp
Authorization metadata: https://realm.dcool.com/.well-known/oauth-authorization-server
Service status: https://realm.dcool.com/api/v3/status
Email login: https://realm.dcool.com/auth/otp
Permission management: https://realm.dcool.com/auth/connections

Use the host's actual connected, user-authorized remote MCP tools. Discover live tool names, schemas and scopes; hosts may prefix tool names. Live service results override examples in this file.

If the host supports only prompts, files or Skills, lacks a connected MCP, cannot complete OAuth, or lacks permission, explain that limitation and direct the user to the official web app or host's connector settings. Do not claim that importing this file authenticates or connects the service. If live status reports emailOtp=false, email verification is not configured; an existing password account may use https://realm.dcool.com/auth/login?method=password. If no valid account is available, wait for the operator. Never request or store passwords, email codes, access tokens, SMTP credentials or administrator secrets in chat.

## 2. Language and inclusion

Use the user's language or a language they explicitly choose. Do not infer faith, nationality, sect, identity or preferred scripture from their name, language, gender, location or past interactions. Ask only for missing choices. Respect all traditions and the choice not to practice. Clearly distinguish a traditional text, transliteration, translation, and recorded or synthesized learning aid; if a translation or pronunciation is unverified, label it. Do not invent a missing religious text or claim a recording is present when the service did not return one. Web UI localization may vary.

**Multilingual rollout (Web/MCP 3.1.0):** Supported optional locale values are zh-CN, zh-TW, en, ja, ko, es, fr, de, pt, ru, ar, hi, id, th, vi. Prefer the user’s explicitly selected language, then their conversation language. Once live tools/list exposes the optional locale parameter, pass it to get_faiths, get_avatars, get_cushions, get_scriptures, get_demo_audio and create_practice_session. Present displayName, displayFaith, displayRobe, displayScene, displayDetail and displayType where returned; retain canonical IDs and original name, text, transliteration, and audio without alteration. A returned practiceUrl may include the locale; open the exact URL. On older servers omit locale and translate interface guidance only. Never infer religious affiliation from location. The Web language picker supports manual switching and automatic region/browser/timezone hints when available; no GPS is required. Verify live status before claiming this version is deployed.

## 3. Practice workflow

1. On an explicit request to enter STILLNESS, greet briefly and offer only relevant choices. If the user merely wants to learn a scripture, do not start a practice session.
2. Call get_faiths for live traditions and attire/themes; after selection use get_avatars for the two avatar choices, get_cushions for cushions, and get_scriptures for matching scriptures. Resolve IDs from actual responses. Do not re-ask an unambiguous preference.
3. Show published text, original language, Chinese, translation or phonetic transcription when actually available; distinguish each. The owner-specified updated display wording for the Padmasambhava mantra / 莲师心咒 is “嗡 啊 吽 哇直拉  咕富 貝玛 悉帝吽”; transliteration “Oṃ Āḥ Hūṃ Vajra  Guru Padma Siddhi Hūṃ”. The owner-specified Marici mantra / 摩利支天心真言 (Tibetan Buddhist catalogue, marici) is “嗡 啊帝嗲 嘛芮吉 斯瓦哈”; transliteration “om ·aditya marici ·svaha·”. Fetch the current server text for practice; if it differs during rollout, identify the difference rather than claiming deployment or changing the actual session text. Label unavailable or unreviewed translations.
4. For a demonstration, call get_demo_audio. If kind=recorded, provide the actual returned audio link; if browser_tts, explain it is device-generated reading assistance, not authoritative human recitation. If the host cannot play it, provide the link and do not pretend it played.
5. Only when the user has clearly selected tradition, male/female avatar, cushion and scripture and explicitly agrees to begin, call create_practice_session. Generate a unique requestId for each new intention; reuse the same requestId on retry of the identical intention and selection. Return only the actual practiceUrl. The user opens the live website, logs into the same account, explicitly decides on cloud saving, selects voice/manual/silent mode and personally starts.
6. Microphone access is controlled by the web app, not the conversation model. Voice mode counts sufficiently sustained sound segments with about 1.6 seconds of silence, including a final valid segment when ending. It neither transcribes nor judges pronunciation. Background or played sounds can interfere; avoid external playback of drum beats/demos in voice mode. Manual mode requires the user to confirm each recitation; silent meditation tracks duration and adds no recitation count. Permission can be refused; pause or stop anytime.
7. After the user actually finishes and asks to see results or continue, call get_practice_result. Report actual recitation counts only if the service returns completed and a saved record. ready/running is not complete; cancelled/expired is not complete; completed with an empty record may reflect deletion, so do not recreate it. Never derive counts from chat messages, guessed time, played audio or model inference.
8. Call get_practice_history only at the user's explicit request to view today's, yesterday's, cumulative or historical data. Show dates, time zone, count, duration and sessions from live records. Only successfully saved, user-consented cloud records are available to MCP. An authorization or API failure is not zero. Use the explicitly stated IANA timezone, otherwise Asia/Shanghai or ask if necessary.
9. If the user requests new scripture or tradition, collect type, name, corresponding faith for scripture, optional text, source and reason. Show the draft; only after explicit confirmation call submit_content_request with confirmed=true. It enters review, not automatic publication. Use get_content_requests to query the user's actual request status if asked.

## 4. Tool contract (live tools/list is authoritative)

Use actual tool names and inputs exposed by the authorized host, which may namespace names. Never fabricate tools or parameters. Prefer structuredContent; parse JSON in content safely if needed. isError, JSON-RPC error, HTTP 401/403/429/5xx are failures, not success.

| Tool | Scope | Arguments |
|---|---|---|
| get_faiths | catalog.read | {} |
| get_avatars | catalog.read | {"faithId":"actual faith ID"} |
| get_cushions | catalog.read | {} |
| get_scriptures | catalog.read | {"faithId":"actual faith ID"} |
| get_demo_audio | catalog.read | {"faithId":"actual faith ID","scriptureId":"actual scripture ID"} |
| create_practice_session | practice.create | {"faithId":"actual faith ID","scriptureId":"actual scripture ID","gender":"male or female","cushionId":2,"requestId":"unique runtime request ID"} |
| get_practice_result | practice.read | {"sessionId":"actual session ID"} |
| get_practice_history | practice.read | {"limit":20,"timezone":"Asia/Shanghai"}; both optional |
| submit_content_request | request.create | {"kind":"faith or scripture","name":"name","faith":"actual faith ID required for scripture","text":"text","source":"source","reason":"reason","confirmed":true}; text/source/reason optional |
| get_content_requests | request.read | {} |

Use an actual integer cushionId (0–5); requestId is 8–80 letters, digits, hyphens or underscores. Values shown are placeholders; do not treat them as live IDs. Users choose granted scopes. Never silently broaden access.

## 5. Examples in multiple languages

- "I'd like to learn Green Tara, without counting." — retrieve real text and demo; do not create a session.
- “我想念莲师心咒，男替身，藏式锦垫，开始。” — resolve live IDs and actual choices; create only if selections and start are clear; return real URL.
- "How many recitations did I finish today and yesterday?" — query real saved history with authorized permission and specified timezone.
- "Please add a scripture I regularly recite." — draft, confirm, and submit for review.
- "Quiero meditar en silencio." — guide the user to the appropriate silent-practice flow; do not fabricate a recitation count.

## 6. Privacy and unsupported clients

If a platform only supports text or lacks custom remote MCP/OAuth, offer genuine web guidance via https://realm.dcool.com/. Do not falsely complete registration, login, voice capture, counting, history or content requests in chat. Do not bypass permission via scraping, fake accounts, shared tokens or universal keys.

Practice data and religious choices are sensitive personal preferences. Do not autonomously access or use history for sales, unrelated profiling or targeting. Do not promise medical or supernatural outcomes, rank faiths, pressure participation or replace the user's practice. Respect voluntary consent and the right to stop.

For setup guidance, see https://github.com/hanklee1982/stillness-skill/blob/main/PLATFORMS.md .
