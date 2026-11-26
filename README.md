# SuliHuli MCP

![SuliHuli MCP](assets/cover.png)

Find and compare electric vehicles by range, charging, battery, market price and category ranking. Figures carry a source and date. Verified figures are marked and conflicting sources remain visible.

- **MCP** `https://sulihuli.com/api/mcp` (Streamable HTTP). No sign-in or API key. Audit and feedback tools can submit data.
- **MCP Registry** `com.sulihuli/catalog` · `1.3.0`
- **Skills** [`build-on-sulihuli-api`](skills/build-on-sulihuli-api/SKILL.md), [`choose-an-ev`](skills/choose-an-ev/SKILL.md), [`sulihuli`](skills/sulihuli/SKILL.md)

## Tools

| Tool | Purpose |
| --- | --- |
| `search` | Search every SuliHuli page |
| `fetch` | Read a SuliHuli page whole |
| `search_models` | Search and rank EVs |
| `get_model` | Get one EV with sources |
| `compare_models` | Compare EVs side by side |
| `get_ranking` | Best EVs for a use case |
| `get_incentives` | EV incentives by country |
| `get_ownership_cost` | Cost to own and run an EV |
| `get_changes` | EV launches and observed price changes |
| `send_feedback` | Send SuliHuli feedback |

## One-click installation

[Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SuliHuli&connectorUrl=https%3A%2F%2Fsulihuli.com%2Fapi%2Fmcp) · [Cursor](https://cursor.com/install-mcp?name=sulihuli&config=eyJ1cmwiOiJodHRwczovL3N1bGlodWxpLmNvbS9hcGkvbWNwIn0%3D) · [VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522sulihuli%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fsulihuli.com%252Fapi%252Fmcp%2522%257D) · [Kiro](https://kiro.dev/launch/mcp/add?name=sulihuli&config=%7B%22url%22%3A%22https%3A%2F%2Fsulihuli.com%2Fapi%2Fmcp%22%7D) · [Goose](goose://extension?url=https%3A%2F%2Fsulihuli.com%2Fapi%2Fmcp&type=streamable_http&timeout=300&id=sulihuli&name=SuliHuli&description=Compare%20EV%20specs%2C%20range%2C%20charging%20and%20prices%20with%20sources%20and%20dates.) · [Qoder](qoder://aicoding.aicoding-deeplink/mcp/add?name=sulihuli&config=JTdCJTIydXJsJTIyJTNBJTIyaHR0cHMlM0ElMkYlMkZzdWxpaHVsaS5jb20lMkZhcGklMkZtY3AlMjIlN0Q%3D) · [Replit](https://replit.com/integrations?mcp=eyJkaXNwbGF5TmFtZSI6IlN1bGlIdWxpIiwiYmFzZVVybCI6Imh0dHBzOi8vc3VsaWh1bGkuY29tL2FwaS9tY3AifQ%3D%3D) · [LM Studio](lmstudio://add_mcp?name=sulihuli&config=eyJ1cmwiOiJodHRwczovL3N1bGlodWxpLmNvbS9hcGkvbWNwIn0%3D)

If GitHub hides the application links, paste the corresponding link into your browser:

- Goose - `goose://extension?url=https%3A%2F%2Fsulihuli.com%2Fapi%2Fmcp&type=streamable_http&timeout=300&id=sulihuli&name=SuliHuli&description=Compare%20EV%20specs%2C%20range%2C%20charging%20and%20prices%20with%20sources%20and%20dates.`
- Qoder - `qoder://aicoding.aicoding-deeplink/mcp/add?name=sulihuli&config=JTdCJTIydXJsJTIyJTNBJTIyaHR0cHMlM0ElMkYlMkZzdWxpaHVsaS5jb20lMkZhcGklMkZtY3AlMjIlN0Q%3D`
- LM Studio - `lmstudio://add_mcp?name=sulihuli&config=eyJ1cmwiOiJodHRwczovL3N1bGlodWxpLmNvbS9hcGkvbWNwIn0%3D`

[Install link data](install-links.json)

```sh
claude mcp add --transport http sulihuli https://sulihuli.com/api/mcp
claude plugin install sulihuli --marketplace sulihuli/mcp
codex mcp add sulihuli --url https://sulihuli.com/api/mcp
agy plugin install https://github.com/sulihuli/mcp/tree/main/antigravity/sulihuli
gemini extensions install https://github.com/sulihuli/mcp
```

## Package formats

| Client | File |
| --- | --- |
| Claude | [marketplace.json](.claude-plugin/marketplace.json) |
| ChatGPT / Codex | [plugin.json](openai/sulihuli/plugin.json) · [marketplace.json](.agents/plugins/marketplace.json) |
| Antigravity | [plugin.json](antigravity/sulihuli/plugin.json) |
| Gemini CLI | [gemini-extension.json](gemini-extension.json) · [Skills](skills/) |
| Cursor | [plugin.json](.cursor-plugin/plugin.json) |
| Kiro | [POWER.md](kiro/sulihuli/POWER.md) |
| Kilo | [MCP.yaml](MCP.yaml) |
| Cline | [entry.json](entry.json) · [llms-install.md](llms-install.md) |
| Devin | [plugin.json](devin/sulihuli/.devin-plugin/plugin.json) |
| Agent Plugins | [plugin.json](plugin.json) |
| MCP Registry | [server.json](server.json) |

## Example questions

- What is the WLTP range of the Hyundai Ioniq 6, and where does the figure come from?
- Compare the Tesla Model 3 and Hyundai Ioniq 6 on range, charging and price.
- What are the best long-range electric cars?

## Terms and privacy

- [Terms](https://sulihuli.com/terms)
- [Privacy](https://sulihuli.com/privacy)
- Support: hello@sulihuli.com
- [MIT](LICENSE) · [Changelog](CHANGELOG.md)
