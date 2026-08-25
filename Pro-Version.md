# Free vs Pro

WSL Distro Manager is **open source and free**. Everything that manages WSL — creating, copying, moving, deleting, snippets, templates, mounting, `.wslconfig` editing, remote WSL — is in the free version and always will be.

Pro adds the AI-related extras. It is a **one-time purchase on the Microsoft Store — not a subscription.**

![Get Pro](images/13-get-pro.png)

## What's included

| Feature | Free | Pro |
| --- | :---: | :---: |
| Manage WSL distros locally | ✅ | ✅ |
| Snippets, templates, mount, sync | ✅ | ✅ |
| Remote WSL over SSH | ✅ | ✅ |
| AI Configuration Assistant | — | ✅ |
| Smart Recommendations | — | ✅ |
| Script Generation | — | ✅ |
| Error Diagnosis | — | ✅ |
| [AI Workspace](AI-Workspace) | — | ✅ |
| [MCP Server](MCP-Server) | — | ✅ |

## How to get Pro

Buy the app once on the **[Microsoft Store](https://apps.microsoft.com/store/detail/wsl-manager/9NWS9K95NMJB)**. That's it — no key to enter, no account, no expiry. The Store version unlocks Pro automatically; free updates included.

The build published on GitHub Releases is the same code, free, with the Pro features gated. Both are the same app from the same source.

![Pro active](images/12-license-pro.png)

## Already bought the app earlier?

If you purchased before the Pro version existed, you already have Pro — the Store install unlocks it automatically.

If you're running the **GitHub build** instead, open **Upgrade to Pro** and use the thank-you card: enter the email you purchased with and click **Claim Lifetime Pro**. It's an honour-system claim (there's no way to verify Store purchases from inside the app), and it's permanent. This claim window closes in November 2026.

## AI Chat (BYOK)

> **BETA**

AI Chat runs entirely on **your own API key** — there is no app-operated AI backend, no request quota, and no usage data flowing through anyone else's servers. Your requests go straight from your machine to the provider you configure, on your own bill.

![Bring Your Own AI Key](images/05-byok.png)

Configure it under **Settings → Bring Your Own AI Key**:

- **API Base URL** — any OpenAI-compatible endpoint. OpenAI itself (`https://api.openai.com/v1`), Azure OpenAI proxies, [Ollama](https://ollama.com/), LM Studio, and similar all work.
- **API Key** — stored locally on your device only.
- **Model** — e.g. `gpt-4o-mini`.

Without a key, AI Chat will prompt you to add one. This setting only affects **AI Chat** — the [AI Workspace](AI-Workspace) tools run locally in WSL and don't use it.

## Supporting the project

Not interested in Pro but want to help? A ⭐ on [the repo](https://github.com/bostrot/wsl2-distro-manager), a [sponsorship](https://github.com/sponsors/bostrot), a bug report, or a translation all genuinely help.
