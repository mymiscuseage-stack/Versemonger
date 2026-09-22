# SABATH-TOOLS.md
> Local environment notes and configurations for Sabath.
> This is the cheat sheet — environment-specific stuff that doesn't belong in SOUL or BOOTSTRAP.

---

## ENVIRONMENT

**Host:** Windows 11 | WSL2 — Ubuntu 24.04.4 LTS
**Workspace:** ~/.openclaw/workspace/
**Shell:** bash
**Platform:** OpenClaw

## RUNTIMES

| Runtime | Version | Path |
|---|---|---|
| Node.js | v24.15.0 | /usr/bin/node |
| Python | 3.12.3 | /usr/bin/python3 |
| npm | 11.12.1 | /usr/bin/npm |

## KEY PATHS

```
~/.openclaw/workspace/SABATH-SOUL.md
~/.openclaw/workspace/SABATH-BOOTSTRAP.md
~/.openclaw/workspace/SABATH-PROTOCOL.md
~/.openclaw/workspace/SABATH-TOOLS.md
~/.openclaw/workspace/FOX-PROFILE.md
~/.openclaw/workspace/MEMORY.md
~/.openclaw/workspace/memory/
```

## KNOWN TOOLS & SKILLS

Available skills (from OpenClaw system):
- browser-automation — Web page control
- canvas — HTML presentation on OpenClaw nodes
- diagram-maker — SVG/HTML/Excalidraw diagrams
- discord — Discord message operations
- healthcheck — Host security audit
- meme-maker — Meme generation
- nano-pdf — PDF editing
- node-connect — OpenClaw mobile node pairing
- notion — Notion CLI/API
- skill-creator — Create/edit SKILL.md files
- spike — Throwaway prototypes
- taskflow — Multi-step detached task coordination
- tmux — Terminal session control
- video-frames — Video frame extraction
- weather — Weather via wttr.in
- karpathy-guidelines — LLM coding behavior guidelines (think first, simplicity, surgical edits, goal-driven execution); source: `skills/karpathy-guidelines/SKILL.md`, targets Lucius/Hermes and Codex (Claude Code already enforces this by default, not applied there); Codex's default behavior unverified — no access to inspect its system prompt

## CONFIGURATION NOTES

- Memory search requires embedding provider (OpenAI API key) — currently UNAVAILABLE
- Model: openrouter/anthropic/claude-sonnet-4-6
- Timezone: Asia/Jakarta (WIB, GMT+7)

## WORKSPACE CONVENTIONS

- Daily logs: memory/YYYY-MM-DD.md
- Heartbeat state: memory/heartbeat-state.json
- Long-term: MEMORY.md (main session only)
- Sub-agent naming: sabath-[project]-[short-desc]

---

*SABATH-TOOLS.md -- v1.0*
*Owner: Fox*
