---
id: 1556
url: https://sessiongraph.ai/
title: SessionGraph — Visualize your coding agent history
domain: sessiongraph.ai
source_date: '2026-11-27'
tags:
- cli-tool
- ai
- javascript
summary: SessionGraph is a local tool that collects session histories from many coding
  agents (such as Claude Code, Codex, Cursor, and OpenCode) into one searchable, interactive
  graph. You can run it with `npx sessiongraph`, which indexes your sessions and opens
  a desktop app, with everything staying on your machine. It also supports searching
  across sessions via a CLI-style tool or HTTP API, and lets you compare graphs with
  friends and colleagues.
fetch_status: success
summarizer_model: global.anthropic.claude-haiku-5-5
---

# SessionGraph — Visualize your coding agent history

Visualize & search your coding agent history
============================================

Bring all your coding agent sessions together in one interactive graph. Compare with your friends and colleagues.

$`npx sessiongraph`Copy command

[Explore graphs](/explore)

Click a session · Drag to rotate · Pinch or Ctrl + scroll to zoomTap a session · Pinch to zoom · Swipe up to keep reading

Supports your harness
---------------------

SessionGraph normalizes each harness’s session format so you can search and explore them all together.

* ![](data:image/svg+xml,%3csvg%20viewBox='0%200%2024%2024'%20xmlns='http://www.w3.org/2000/svg'%3e%3cpath%20d='M22%2024H2V0h20zM17%204.8H7v14.4h10z'/%3e%3c/svg%3e)OpenCode
* ![](data:image/svg+xml,%3csvg%20viewBox='0%200%2024%2024'%20xmlns='http://www.w3.org/2000/svg'%3e%3cpath%20d='m4.7144%2015.9555%204.7174-2.6471.079-.2307-.079-.1275h-.2307l-.7893-.0486-2.6956-.0729-2.3375-.0971-2.2646-.1214-.5707-.1215-.5343-.7042.0546-.3522.4797-.3218.686.0608%201.5179.1032%202.2767.1578%201.6514.0972%202.4468.255h.3886l.0546-.1579-.1336-.0971-.1032-.0972L6.973%209.8356l-2.55-1.6879-1.3356-.9714-.7225-.4918-.3643-.4614-.1578-1.0078.6557-.7225.8803.0607.2246.0607.8925.686%201.9064%201.4754%202.4893%201.8336.3643.3035.1457-.1032.0182-.0728-.164-.2733-1.3539-2.4467-1.445-2.4893-.6435-1.032-.17-.6194c-.0607-.255-.1032-.4674-.1032-.7285L6.287.1335%206.6997%200l.9957.1336.419.3642.6192%201.4147%201.0018%202.2282%201.5543%203.0296.4553.8985.2429.8318.091.255h.1579v-.1457l.1275-1.706.2368-2.0947.2307-2.6957.0789-.7589.3764-.9107.7468-.4918.5828.2793.4797.686-.0668.4433-.2853%201.8517-.5586%202.9021-.3643%201.9429h.2125l.2429-.2429.9835-1.3053%201.6514-2.0643.7286-.8196.85-.9046.5464-.4311h1.0321l.759%201.1293-.34%201.1657-1.0625%201.3478-.8804%201.1414-1.2628%201.7-.7893%201.36.0729.1093.1882-.0183%202.8535-.607%201.5421-.2794%201.8396-.3157.8318.3886.091.3946-.3278.8075-1.967.4857-2.3072.4614-3.4364.8136-.0425.0304.0486.0607%201.5482.1457.6618.0364h1.621l3.0175.2247.7892.522.4736.6376-.079.4857-1.2142.6193-1.6393-.3886-3.825-.9107-1.3113-.3279h-.1822v.1093l1.0929%201.0686%202.0035%201.8092%202.5075%202.3314.1275.5768-.3218.4554-.34-.0486-2.2039-1.6575-.85-.7468-1.9246-1.621h-.1275v.17l.4432.6496%202.3436%203.5214.1214%201.0807-.17.3521-.6071.2125-.6679-.1214-1.3721-1.9246L14.38%2017.959l-1.1414-1.9428-.1397.079-.674%207.2552-.3156.3703-.7286.2793-.6071-.4614-.3218-.7468.3218-1.4753.3886-1.9246.3157-1.53.2853-1.9004.17-.6314-.0121-.0425-.1397.0182-1.4328%201.9672-2.1796%202.9446-1.7243%201.8456-.4128.164-.7164-.3704.0667-.6618.4008-.5889%202.386-3.0357%201.4389-1.882.929-1.0868-.0062-.1579h-.0546l-6.3385%204.1164-1.1293.1457-.4857-.4554.0608-.7467.2307-.2429%201.9064-1.3114Z'/%3e%3c/svg%3e)Claude Code
* ![](data:image/svg+xml,%3csvg%20viewBox='0%200%2024%2024'%20xmlns='http://www.w3.org/2000/svg'%3e%3cpath%20d='M22.2819%209.8211a5.9847%205.9847%200%200%200-.5157-4.9108%206.0462%206.0462%200%200%200-6.5098-2.9A6.0651%206.0651%200%200%200%204.9807%204.1818a5.9847%205.9847%200%200%200-3.9977%202.9%206.0462%206.0462%200%200%200%20.7427%207.0966%205.98%205.98%200%200%200%20.511%204.9107%206.051%206.051%200%200%200%206.5146%202.9001A5.9847%205.9847%200%200%200%2013.2599%2024a6.0557%206.0557%200%200%200%205.7718-4.2058%205.9894%205.9894%200%200%200%203.9977-2.9001%206.0557%206.0557%200%200%200-.7475-7.0729zm-9.022%2012.6081a4.4755%204.4755%200%200%201-2.8764-1.0408l.1419-.0804%204.7783-2.7582a.7948.7948%200%200%200%20.3927-.6813v-6.7369l2.02%201.1686a.071.071%200%200%201%20.038.052v5.5826a4.504%204.504%200%200%201-4.4945%204.4944zm-9.6607-4.1254a4.4708%204.4708%200%200%201-.5346-3.0137l.142.0852%204.783%202.7582a.7712.7712%200%200%200%20.7806%200l5.8428-3.3685v2.3324a.0804.0804%200%200%201-.0332.0615L9.74%2019.9502a4.4992%204.4992%200%200%201-6.1408-1.6464zM2.3408%207.8956a4.485%204.485%200%200%201%202.3655-1.9728V11.6a.7664.7664%200%200%200%20.3879.6765l5.8144%203.3543-2.0201%201.1685a.0757.0757%200%200%201-.071%200l-4.8303-2.7865A4.504%204.504%200%200%201%202.3408%207.872zm16.5963%203.8558L13.1038%208.364%2015.1192%207.2a.0757.0757%200%200%201%20.071%200l4.8303%202.7913a4.4944%204.4944%200%200%201-.6765%208.1042v-5.6772a.79.79%200%200%200-.407-.667zm2.0107-3.0231l-.142-.0852-4.7735-2.7818a.7759.7759%200%200%200-.7854%200L9.409%209.2297V6.8974a.0662.0662%200%200%201%20.0284-.0615l4.8303-2.7866a4.4992%204.4992%200%200%201%206.6802%204.66zM8.3065%2012.863l-2.02-1.1638a.0804.0804%200%200%201-.038-.0567V6.0742a4.4992%204.4992%200%200%201%207.3757-3.4537l-.142.0805L8.704%205.459a.7948.7948%200%200%200-.3927.6813zm1.0976-2.3654l2.602-1.4998%202.6069%201.4998v2.9994l-2.5974%201.4997-2.6067-1.4997Z'/%3e%3c/svg%3e)Codex
* ![](data:image/svg+xml,%3csvg%20xmlns='http://www.w3.org/2000/svg'%20viewBox='0%200%2024%2024'%3e%3cpath%20fill='currentColor'%20d='m12%201%2010%205.8v10.4L12%2023%202%2017.2V6.8zm0%202.3L4%207.9l8%204.6%208-4.6zM4%2010.2v5.9l7%204v-5.9zm9%204v5.9l7-4v-5.9z'/%3e%3c/svg%3e)Cursor
* ![](data:image/svg+xml,%3csvg%20xmlns='http://www.w3.org/2000/svg'%20viewBox='0%200%2024%2024'%20fill='currentColor'%20aria-hidden='true'%3e%3cpath%20d='M12%200c1.55%206.7%205.3%2010.45%2012%2012-6.7%201.55-10.45%205.3-12%2012C10.45%2017.3%206.7%2013.55%200%2012%206.7%2010.45%2010.45%206.7%2012%200Z'/%3e%3c/svg%3e)Gemini CLI
* ![](/assets/sources/copilot.svg)GitHub Copilot CLI
* ![](/assets/sources/t3.svg)T3 Code
* ![](/assets/sources/cline.svg)Cline
* ![](/assets/sources/roo.svg)Roo Code
* ![](/assets/sources/kilo.svg)Kilo Code
* ![](data:image/svg+xml,%3csvg%20xmlns='http://www.w3.org/2000/svg'%20viewBox='165.29%20165.29%20469.43%20469.43'%20fill='currentColor'%3e%3cpath%20d='M165.29%20165.29H517.36V400H400V282.65H165.29Z'/%3e%3cpath%20d='M165.29%20282.65H282.65V400H400V517.36H282.65V634.72H165.29Z'/%3e%3cpath%20d='M517.36%20400H634.72V634.72H517.36Z'/%3e%3c/svg%3e)Pi
* ![](/assets/sources/amp.svg)Amp
* ![](/assets/sources/continue.svg)Continue
* ![](/assets/sources/qwen.svg)Qwen Code
* ![](/assets/sources/copilot.svg)GitHub Copilot Chat (VS Code)
* ![](/assets/sources/droid.svg)Factory Droid
* ![](/assets/sources/openclaw.svg)OpenClaw
* ![](/assets/sources/hermes.svg)Hermes Agent
* ![](/assets/sources/goose.svg)Goose
* ![](/assets/sources/zed.svg)Zed Agent
* ![](/assets/sources/kiro.svg)Kiro
* ![](/assets/sources/antigravity.svg)Antigravity
* ![](/assets/sources/mistral.svg)Mistral Vibe
* ![](/assets/sources/junie.svg)Junie

* ![](/assets/sources/antigravity.svg)Antigravity CLI
* ![](/assets/sources/antigravity.svg)Antigravity IDE Extension
* ![](/assets/sources/aside.svg)Aside
* ![](/assets/sources/augment.svg)Augment Code
* ![](/assets/sources/cherry.svg)Cherry Studio
* ![](/assets/sources/codebuddy.svg)CodeBuddy
* ![](/assets/sources/codebuff.svg)Codebuff
* ![](/assets/sources/commandcode.svg)Command Code
* ![](/assets/sources/crush.svg)Crush
* ![](/assets/sources/deepseek.svg)DeepSeek Harness
* ![](/assets/sources/devin.svg)Devin CLI
* ![](/assets/sources/devin.svg)Devin Desktop
* ![](/assets/sources/freebuff.svg)Freebuff
* ![](/assets/sources/fx.svg)Fx
* ![](/assets/sources/gajae.svg)Gajae-Code
* ![](/assets/sources/grok.svg)Grok Build
* ![](/assets/sources/jcode.svg)Jcode
* ![](/assets/sources/kilo.svg)Kilo CLI
* ![](/assets/sources/kimchi.svg)Kimchi
* ![](/assets/sources/kimi.svg)Kimi CLI / Code
* ![](/assets/sources/mimo.svg)MiMo Code
* ![](/assets/sources/minimax.svg)MiniMax Code
* ![](/assets/sources/muse.svg)Muse Code
* ![](/assets/sources/mux.svg)Mux
* ![](/assets/sources/octofriend.svg)Octofriend
* ![](data:image/svg+xml,%3csvg%20xmlns='http://www.w3.org/2000/svg'%20viewBox='165.29%20165.29%20469.43%20469.43'%20fill='currentColor'%3e%3cpath%20d='M165.29%20165.29H517.36V400H400V282.65H165.29Z'/%3e%3cpath%20d='M165.29%20282.65H282.65V400H400V517.36H282.65V634.72H165.29Z'/%3e%3cpath%20d='M517.36%20400H634.72V634.72H517.36Z'/%3e%3c/svg%3e)Oh My Pi
* ![](data:image/svg+xml,%3csvg%20viewBox='0%200%2024%2024'%20xmlns='http://www.w3.org/2000/svg'%3e%3cpath%20d='M22%2024H2V0h20zM17%204.8H7v14.4h10z'/%3e%3c/svg%3e)OpenCodeReview
* ![](/assets/sources/prime.svg)Prime Agent
* ![](/assets/sources/proma.svg)Proma
* ![](/assets/sources/generic.svg)Qoder
* ![](/assets/sources/senpi.svg)Senpi / OmO Native
* ![](/assets/sources/unsloth.svg)Unsloth Studio
* ![](/assets/sources/codebuddy.svg)WorkBuddy
* ![](/assets/sources/mimo.svg)Xiaomi MiMo AI
* ![](/assets/sources/zcode.svg)ZCode
[All sources & coverage](https://github.com/arvindell/sessiongraph/blob/main/docs/import-coverage.md)

Create your graph
-----------------

SessionGraph reads your harness' session store, indexes it and opens a desktop app for you to play around. Everything happens locally.

### Run it locally

Paste this into your terminal to open SessionGraph.

$`npx sessiongraph`


CopyCopied!

Prefer installer?

### macOS

[Download for Apple Silicon](https://github.com/arvindell/sessiongraph/releases/latest/download/sessiongraph-darwin-arm64.dmg) 
[Intel Mac](https://github.com/arvindell/sessiongraph/releases/latest/download/sessiongraph-darwin-x64.dmg)

### Windows

[Download installer](https://github.com/arvindell/sessiongraph/releases/latest/download/sessiongraph-win32-x64.exe) 
[MSI installer](https://github.com/arvindell/sessiongraph/releases/latest/download/sessiongraph-win32-x64.msi)

### Linux

[Download AppImage · x64](https://github.com/arvindell/sessiongraph/releases/latest/download/sessiongraph-linux-x64.AppImage) 
Other Linux packages 

x64[DEB](https://github.com/arvindell/sessiongraph/releases/latest/download/sessiongraph-linux-x64.deb)[RPM](https://github.com/arvindell/sessiongraph/releases/latest/download/sessiongraph-linux-x64.rpm)
ARM64[AppImage](https://github.com/arvindell/sessiongraph/releases/latest/download/sessiongraph-linux-arm64.AppImage)[DEB](https://github.com/arvindell/sessiongraph/releases/latest/download/sessiongraph-linux-arm64.deb)[RPM](https://github.com/arvindell/sessiongraph/releases/latest/download/sessiongraph-linux-arm64.rpm)

A database for all your sessions
--------------------------------

Search across your harnesses from one local index. Find an old conversation, pick up where you left off, or look up what changed.

“Find my sessions about invoice retries.”

`search_sessions({ "query": "invoice retries" })`

2 matching sessions

* **Fix duplicate invoice retries**Codex
* **Test invoice retry backoff**Claude Code

Find sessions about invoice retries over HTTP.

`GET /v1/search?query=invoice%20retries`

```
{
  "data": {
    "hits": [
      { "session": { "title": "Fix duplicate invoice retries" } },
      { "session": { "title": "Test invoice retry backoff" } }
    ],
    "total": 2
  }
}
```
