# WhatsApp Sales Scripts

Writes short, consent-first WhatsApp sales conversation flows in BM and English for Malaysian businesses selling through chat.

## What it does

A WhatsApp sales script is a short, consent-first conversation flow for one person who has agreed to be contacted. It helps a seller open clearly, earn permission, ask a few useful questions, offer one relevant next step, and stop when asked. This skill writes the flow, not a broadcast.

## When to use

**Use when:**
- A person opted in at an event, enquiry, or referral.
- An inbound WhatsApp enquiry needs qualification.
- The team needs BM and English versions of one flow.

**Do not use when:**
- There is no evidence of consent. Stop and refer to `pdpa-outreach-check`.
- The user wants a mass broadcast or group post. Refuse.
- The user wants email copy. Use `cold-email-sequence`.
- The user wants timing across channels. Use `follow-up-cadence`.
- The message is a complaint or escalation. Route to a human process.

Trigger phrases: "write a WhatsApp script", "prospect tanya harga di WhatsApp", "follow up lead WhatsApp", "buat script WhatsApp dalam BM".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/whatsapp-sales-scripts` | `.claude/skills/whatsapp-sales-scripts` |
| OpenAI Codex | `~/.agents/skills/whatsapp-sales-scripts` | `.agents/skills/whatsapp-sales-scripts` |
| OpenCode | `~/.config/opencode/skills/whatsapp-sales-scripts` | `.opencode/skills/whatsapp-sales-scripts` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/whatsapp-sales-scripts.git ~/.claude/skills/whatsapp-sales-scripts
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/whatsapp-sales-scripts.git ~/.agents/skills/whatsapp-sales-scripts
```

Older Codex builds read `~/.codex/skills/whatsapp-sales-scripts` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/whatsapp-sales-scripts.git ~/.config/opencode/skills/whatsapp-sales-scripts
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

```
## Consent Record
[Who, when, where, and what they agreed to]

## Opener
[BM / EN]

## Qualification
[Two or three questions]

## Value and Next Step
[One idea and one ask]

## Stop Path
[Plain opt-out and confirmation]

## QA Notes
[Consent, language, risks]
```

Worked example (fictional): AwanPOS, a Kuala Lumpur POS software company, messages Puan Lim of Kedai Kopi Sri Murni, a fictional coffee shop. She opted in at a small-business event and ticked the contact box. Sender: Farid.

Opener BM: "Hai Puan Lim, saya Farid dari AwanPOS. Puan daftar di booth kami di SME BizExpo minggu lalu dan setuju kami hubungi di WhatsApp. Boleh saya tanya satu soalan tentang cara Puan rekod jualan harian?" Qualification: "Sekarang guna POS atau tulis tangan?" and "Berapa ramai staff yang handle kaunter?" Next step: "Kalau sesuai, saya boleh tunjuk demo 10 minit Khamis atau Jumaat." Stop path: "Kalau tidak mahu, balas 'stop' dan saya tak mesej lagi."

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 9/10 cases (mean score 90.4) on 2026-12-06.

## Regional notes

Consent comes first. Record how the person opted in and what they agreed to receive. A number in a group, a directory, or a friend's contact list is not consent. Honour "stop", "jangan mesej", or any equivalent immediately.

WhatsApp Business policy governs business messaging, template messages, and the service window; these rules change, so check the current policy. Do not use personal WhatsApp for bulk sales, add people to groups without consent, or automate sends. This is not legal advice; for PDPA questions, refer to `pdpa-outreach-check`.

**Portability notes (SEA):** WhatsApp availability, consent norms, and local regulators differ by country. Keep the consent-first flow; verify local rules.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
