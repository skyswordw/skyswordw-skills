# skyswordw-skills

A small marketplace of practical [Claude Code](https://code.claude.com) skills. Each skill
also ships an `agents/openai.yaml` adapter, so it works as a Codex skill too.

## Install

```text
/plugin marketplace add skyswordw/skyswordw-skills
/plugin install tailscale-admin@skyswordw-skills
/plugin install x-twitter-scraper@skyswordw-skills
/plugin install express-tracking@skyswordw-skills
```

Refresh later with `/plugin marketplace update skyswordw-skills`.

## Skills

| Skill | What it does |
|---|---|
| **tailscale-admin** | Manage a Tailscale tailnet through the v2 API - devices, auth keys, users, DNS, routes, ACL policy, services, logs, webhooks - with dry-run previews. Secrets stay in a local, untracked env. |
| **x-twitter-scraper** | Use Xquik for X/Twitter data workflows through REST API, MCP, webhooks, SDKs, and confirmation-gated actions. |
| **express-tracking** | Track courier shipments via Kuaidi100 and return a concise Chinese logistics summary. Bring your own Kuaidi100 credentials in a project-local `.env.local`. |

## Secrets

These skills never bundle credentials. Provide your own via the environment or a project-local
`.env.local`; nothing secret is committed, and the skills are written to keep keys out of tracked files.

## License

[MIT](./LICENSE) © skyswordw
