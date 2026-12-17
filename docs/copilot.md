# SponsorUnited in Microsoft Copilot and GitHub Copilot

SponsorUnited works in **GitHub Copilot in VS Code** and in **Microsoft 365
Copilot** through an agent your organization builds. The table shows each
Copilot.

| Copilot | Works? | Why |
| --- | --- | --- |
| GitHub Copilot in VS Code | Yes | Follow "GitHub Copilot in VS Code" below. |
| Microsoft 365 Copilot, with an agent your organization builds | Should work, not tested yet | Your IT team follows "Microsoft 365 Copilot" below. SponsorUnited has not yet tested it end to end. |
| Copilot Studio | Not yet | Copilot Studio requires a client secret. SponsorUnited's sign-in has none, by design. ([Copilot Studio docs](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent)) |
| Microsoft Copilot app (copilot.microsoft.com) | No | It connects only to a fixed list of Microsoft and Google services. ([Microsoft help](https://support.microsoft.com/en-us/microsoft-copilot/connecting-microsoft-copilot-to-other-services)) |

## GitHub Copilot in VS Code

### What you need

- A SponsorUnited account (the email and password you use on sponsorunited.com).
- [VS Code](https://code.visualstudio.com/) with GitHub Copilot, signed in.
- On a Copilot Business or Enterprise plan, your GitHub admin must turn on the
  **MCP servers in Copilot** policy. It is off by default.
  ([GitHub docs](https://docs.github.com/en/copilot/how-tos/provide-context/use-mcp/extend-copilot-chat-with-mcp))

### 1. Add the server

In the folder you open in VS Code, create a file named `.mcp.json` with this.
If the file already has `mcpServers`, add only the `sponsorunited` entry inside it.

```json
{
  "mcpServers": {
    "sponsorunited": {
      "type": "http",
      "url": "https://mcp.sponsorunited.ai/mcp",
      "tools": ["*"],
      "oauthClientId": "42bo6cpi9a4g07jc25e5261ghs"
    }
  }
}
```

Already added SponsorUnited in `.vscode/mcp.json` with `oauth.clientId`? Recent
VS Code versions mark that "Partially supported by Copilot". Click
**Migrate...**: VS Code moves it to `.mcp.json` in the form above.

### 2. Sign in

1. Open the Command Palette and run **MCP: List Servers**.
2. Pick **sponsorunited**, then **Start Server**.
3. VS Code asks to sign in. Allow it. A browser page opens on
   `login.sponsorunited.ai`. Sign in with your SponsorUnited email and password.
4. Go back to VS Code. The server now shows as running, with its tools.

### 3. Try it

Open Copilot Chat in **Agent** mode and ask something like:

> Using SponsorUnited, what tools do you have?

### Limits

- **At most 128 tools in one request,** across every server you have on.
  SponsorUnited's tools count toward it.
  ([VS Code docs](https://code.visualstudio.com/docs/agents/run/tools))
- SponsorUnited's prompts show as `/mcp.sponsorunited.<prompt>` in chat.
  ([GitHub docs](https://docs.github.com/en/copilot/how-tos/provide-context/use-mcp/extend-copilot-chat-with-mcp))

## Microsoft 365 Copilot

Someone in your IT team builds a Microsoft 365 Copilot agent that uses
SponsorUnited, once. Your colleagues then sign in to it from Copilot Chat.

### What you need

- A SponsorUnited account for each person who uses the agent.
- A developer with VS Code and the
  [Microsoft 365 Agents Toolkit](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/build-mcp-plugins)
  6.12.0 or later.
- Your Microsoft 365 tenant must allow custom app upload, and Copilot must be on.
  ([Microsoft docs](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/build-mcp-plugins))

### Values to copy

| Field | Value |
| --- | --- |
| MCP server URL | `https://mcp.sponsorunited.ai/mcp` |
| Authentication | OAuth (with static registration) |
| Client ID | `5cpagqi3f1cl2iuof6do4vvf8i` |
| Client secret | leave empty |
| Scope | `https://mcp.sponsorunited.ai/mcp/invoke` |

### 1. Build the agent

1. In VS Code, open **Microsoft 365 Agents Toolkit** and click
   **Create a New Agent/App** > **Declarative Agent**.
2. Choose **Add an Action** > **Start with an MCP Server**, and paste the
   **MCP server URL**.
3. Choose **OAuth (with static registration)**. Paste the **Client ID** and the
   **Scope**. Leave the client secret empty.
4. Pick a folder and a name for the agent.

### 2. Let any app use the sign-in

The toolkit registers the sign-in in the
[Teams Developer Portal](https://dev.teams.microsoft.com/) under **Tools** >
**OAuth client registration**. Open it and set **Restrict usage by app** to
**Any Teams app**. Otherwise every SponsorUnited call fails with a 404.
([Microsoft docs](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication-oauth))

### 3. Publish and sign in

1. In the toolkit, under **Lifecycle**, click **Provision**.
2. Open [Copilot Chat](https://m365.cloud.microsoft/chat), pick the agent under
   **Agents**, and ask something.
3. Click **Sign in to** the agent. Sign in with your SponsorUnited email and
   password on `login.sponsorunited.ai`.

To give the agent to the whole company, your Microsoft 365 admin deploys it
from the Microsoft 365 admin center.

### Limits

- The agent uses its own instructions, written when you build it. Microsoft's
  docs don't say whether it also reads SponsorUnited's server instructions.
  ([Microsoft docs](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/build-mcp-plugins))

## Good to know

- **You stay signed in.** Sign-in lasts up to 30 days.
- **Changed your SponsorUnited password?** Access stops within 15 minutes. Sign
  in again.

## If something goes wrong

| What you see | What to do |
| --- | --- |
| The sign-in page shows `redirect_uri` or an invalid redirect error | Contact your SponsorUnited account team. They need to allow your app's sign-in address. |
| Every SponsorUnited call in Microsoft 365 Copilot fails with 404 | Set **Restrict usage by app** to **Any Teams app** (step 2). |
| VS Code shows no SponsorUnited tools | Ask your GitHub admin to turn on **MCP servers in Copilot**. |
| VS Code says the server is "Partially supported by Copilot" | Click **Migrate...** (step 1). |
| SponsorUnited isn't in **MCP: List Servers** | Trust the folder: run **Workspaces: Manage Workspace Trust**. |
| The sign-in page says your email or password is wrong | Use the same email and password you use on sponsorunited.com. |
| The sign-in page asks for a code | Check your email for a code from SponsorUnited and type it in. |

Still stuck? Contact your SponsorUnited account team.
