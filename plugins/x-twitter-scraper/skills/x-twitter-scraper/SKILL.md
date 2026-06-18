---
name: x-twitter-scraper
description: Use when an agent needs X/Twitter data workflows with Xquik, including search, user lookup, tweet lookup, monitoring setup, MCP setup, webhook workflows, SDK use, or confirmation-gated actions.
---

# X Twitter Scraper

## Scope

Use this skill to guide Xquik API, MCP, webhook, SDK, and extraction workflows for X/Twitter data automation.

Source truth:

- Public docs: `https://docs.xquik.com`
- Package: `x-developer@2.4.16`
- Source plugin: `https://github.com/Xquik-dev/x-twitter-scraper`

## Required Setup

- Provide an Xquik API key via `XQUIK_API_KEY` or a local, git-ignored `.env.local`.
- Keep API keys in local environment, keychain, or local env files only.
- Do not paste credentials into tracked files, prompts, PRs, issues, or logs.

## Workflow

1. Identify the user task: search, account lookup, tweet lookup, media, monitoring, webhook delivery, MCP setup, SDK use, or a gated write action.
2. Read the current public docs before using an endpoint you have not used recently.
3. Prefer read-only API calls for exploration.
4. For actions that can create, update, send, subscribe, monitor, or otherwise change state, ask for explicit confirmation before execution.
5. Normalize outputs into concise records with source URL, timestamp, and the relevant IDs.
6. When using SDK examples, pin snippets to `x-developer@2.4.16` unless source truth shows a newer published version.

## MCP

Use the hosted Xquik MCP only with a user-provided API key. Keep MCP setup instructions public-safe and generic:

- Use the public docs for current install steps.
- Store secrets in the client secret store or local environment.
- Keep setup instructions limited to documented Xquik behavior.

## Public Communication Rules

- Say "Xquik API", "REST API", "MCP", "SDKs", or "webhooks".
- Keep public examples limited to documented Xquik behavior.
- Use only documented capabilities and tested examples.
- Do not include credential values or private URLs in examples.

## References

- Xquik docs: `https://docs.xquik.com`
- NPM package: `https://www.npmjs.com/package/x-developer`
- Source plugin: `https://github.com/Xquik-dev/x-twitter-scraper`
