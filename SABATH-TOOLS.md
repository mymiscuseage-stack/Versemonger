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
- n8n — Self-hosted workflow automation (webhook/cron-triggered); lihat "N8N — AUTOMATION LAYER" di bawah
- nano-pdf — PDF editing
- node-connect — OpenClaw mobile node pairing
- notion — Notion CLI/API
- skill-creator — Create/edit SKILL.md files
- spike — Throwaway prototypes
- taskflow — Multi-step detached task coordination
- tmux — Terminal session control
- video-frames — Video frame extraction
- weather — Weather via wttr.in

## N8N — AUTOMATION LAYER

**Peran:** n8n bukan sub-agent — dia tidak mengambil keputusan. Posisinya
"tangan" otomatis di bawah Sabath: menjalankan automasi terjadwal (cron)
atau event-driven (webhook) yang bukan tugas satu-shot percakapan.

**Lokasi & akses:**
- Compose file: `n8n/docker-compose.yml` (root repo)
- UI: http://localhost:5678 — jalan di mesin Fox (Windows/WSL2), bukan di
  sandbox tempat Sabath/sub-agent eksekusi
- Data: named volume Docker `n8n_data`, persisten, timezone `Asia/Jakarta`

**Arah komunikasi:**
1. **Sabath → n8n (dispatch):** Sabath panggil Webhook node n8n via HTTP
   kalau butuh automasi yang lebih pas dijalankan sebagai workflow
   (multi-step, terjadwal, integrasi API eksternal) daripada script
   sekali pakai.
2. **n8n → Sabath (notify):** Sabath bukan server yang standby nerima
   HTTP request langsung, jadi jalur baliknya lewat **Discord** — n8n
   post event ke channel tertentu, Sabath baca lewat skill `discord`.
   Bergantung pada Discord bot setup (lihat blocker di SABATH-BOOTSTRAP.md).

**Batasan otonomi** (turunan dari Autonomy Boundaries di SABATH-BOOTSTRAP.md):
- Workflow yang sifatnya baca-data/notifikasi → Sabath boleh pantau &
  proses langsung.
- Workflow yang aksinya irreversible (kirim pesan ke luar, posting
  publik, transaksi) → tetap butuh approval Fox eksplisit sebelum
  di-trigger, sama seperti aksi irreversible lainnya.

**Keamanan:** Credentials dan `N8N_ENCRYPTION_KEY` yang tersimpan di n8n
diperlakukan setara konteks Fox — tidak boleh diekspos ke sistem eksternal
tanpa izin eksplisit (Red Line di AGENTS.md).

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
