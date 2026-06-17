# XenonFlare Agent Skills

Public companion skills for the [XenonFlare remote MCP connector](https://mcp.xenonflare.com/mcp). Use them with Claude.ai, Claude Desktop, or Claude Code after connecting the MCP server.

**Repository:** https://github.com/Xenon-Flare/xenonflare-claude-skills

## Skills

| Skill | Folder | Purpose |
|-------|--------|---------|
| **XenonFlare SEO Workspace** | [`xenonflare-seo-workspace/`](./xenonflare-seo-workspace/) | Audit sites, read SEO/GEO issues, GSC data, analytics, backlinks, and queue scans from chat |

## Connect MCP first

1. In Claude, add custom connector: `https://mcp.xenonflare.com/mcp`
2. Sign in with your XenonFlare account when OAuth starts
3. Approve access on **Developer → Claude → Authorize**

Setup guide: [xenonflare.com/docs/integrations/claude](https://xenonflare.com/docs/integrations/claude)

## Install a skill

Add this repository (or a skill folder) in Claude's Skills settings, or reference the skill GitHub URL when submitting to the Claude Connectors Directory.

Each skill is a folder with a `SKILL.md` file:

```
xenonflare-seo-workspace/
├── SKILL.md
├── tools-reference.md
└── examples.md
```

## Requirements

- XenonFlare account (**Free plan or higher**)
- MCP connector authorized for your workspace
- Google Search Console connected in the web app (optional — only needed for GSC query/page tools)

Free includes Developer API keys and Claude MCP; paid plans increase scan, crawl, and GEO quotas.

## Links

- MCP server: https://mcp.xenonflare.com/mcp
- Developer API docs: https://xenonflare.com/docs/developer-api
- Privacy: https://xenonflare.com/privacy
- Support: support@xenonflare.com

## License

MIT — see [LICENSE](./LICENSE).
