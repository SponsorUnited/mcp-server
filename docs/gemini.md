# SponsorUnited in Gemini

SponsorUnited works in the **Gemini CLI**. The other Gemini apps can't connect
yet. The table says why.

| Gemini app | Works? | Why |
| --- | --- | --- |
| Gemini CLI | Yes | Follow the steps below. |
| Gemini Enterprise (Standard, Plus, Business, Gemini Team) | Not yet | Gemini Enterprise requires a client secret. SponsorUnited's sign-in has none, by design. ([Gemini Enterprise docs](https://docs.cloud.google.com/gemini-enterprise/client/team/admin/custom-mcp-server)) |
| Gemini app (gemini.google.com), work or school account | No | Google doesn't offer custom apps to work or school accounts. ([Google help](https://support.google.com/gemini/answer/17209137)) |
| Gemini app (gemini.google.com), personal account | Not yet | Not tested. Custom apps there are for personal accounts in the US only. ([Google help](https://support.google.com/gemini/answer/17209137)) |

## What you need

- A SponsorUnited account (the email and password you use on sponsorunited.com).
- [Gemini CLI](https://geminicli.com/docs/get-started/), installed and signed in
  with one of these: a Gemini API key, a Google Cloud project, or Vertex AI.
  Signing in with a plain Google account no longer works: since 18 June 2026,
  Google sends those users to Antigravity CLI instead.
  ([Gemini CLI sign-in](https://geminicli.com/docs/get-started/authentication/))
- A web browser on the same computer. Sign-in opens a browser page.

## 1. Add the server

SponsorUnited only accepts sign-ins that come back on port `53283`, so set that
address before you sign in. Gemini CLI picks a random port otherwise. Open your
Gemini settings file, `~/.gemini/settings.json` (create it if it does not exist),
and add this. If the file already has `mcpServers`, add only the `sponsorunited`
entry inside it.

```json
{
  "mcpServers": {
    "sponsorunited": {
      "httpUrl": "https://mcp.sponsorunited.ai/mcp",
      "oauth": {
        "enabled": true,
        "clientId": "2c2glldqdl5jimqnvn57ri1m77",
        "redirectUri": "http://localhost:53283/oauth/callback"
      }
    }
  }
}
```

## 2. Sign in

1. Start Gemini CLI: run `gemini`.
2. Type `/mcp auth sponsorunited` and press Enter.
3. A browser page opens on `login.sponsorunited.ai`. Sign in with your
   SponsorUnited email and password.
4. When the page says you are signed in, go back to the terminal.

## 3. Try it

Type `/mcp list` and check that `sponsorunited` shows as `Ready`, with its
tools. Then ask something like:

> Using SponsorUnited, what tools do you have?

## Limits

- **Tool names over 63 characters are shortened.** Gemini shows each tool as
  `mcp_sponsorunited_<tool>`, and every SponsorUnited name stays under that
  limit.
  ([Gemini CLI MCP docs](https://geminicli.com/docs/tools/mcp-server/))
- Gemini CLI reads SponsorUnited's server instructions, its prompts and its
  resources, the same as Claude does.
  ([Gemini CLI MCP docs](https://geminicli.com/docs/tools/mcp-server/))
- Your Gemini CLI admin can limit which MCP servers you may add.
  ([Gemini CLI settings](https://geminicli.com/docs/reference/configuration/))

## Good to know

- **You stay signed in.** Sign-in lasts up to 30 days.
- **Changed your SponsorUnited password?** Access stops within 15 minutes. Run
  `/mcp auth sponsorunited` again and use the new password.
- **Remove it:** delete the `sponsorunited` entry from `~/.gemini/settings.json`.

## If something goes wrong

| What you see | What to do |
| --- | --- |
| The sign-in page shows `redirect_uri` or an invalid redirect error | `redirectUri` is missing or different from step 1. Copy it again exactly, then sign in again. |
| Gemini says "This client is no longer supported for Gemini Code Assist for individuals" | Sign in to Gemini CLI with a Gemini API key or a Google Cloud project instead (see "What you need"). |
| The browser can't reach `localhost:53283` | Another program is using port 53283. Close it, or restart your computer, then sign in again. |
| The sign-in page says your email or password is wrong | Use the same email and password you use on sponsorunited.com. |
| The sign-in page asks for a code | Check your email for a code from SponsorUnited and type it in. |

Still stuck? Contact your SponsorUnited account team.
