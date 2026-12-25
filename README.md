# Envisioning foresight skills

These four skills let your AI agent use Envisioning's foresight method and research.

- **foresight** runs the full method. The agent frames a strategic question, scans for signals of change, checks each claim against its sources, places the signals by category, readiness and horizon, checks timing claims against graded past forecasts, and writes a radar with every source cited.
- **forecast-check** checks one claim about the future. The agent pins the claim down (what, by whom, by when, measured how), looks up how similar published forecasts were graded, reads the readiness of the technology involved, and tells you how much weight to give the claim, with every source cited.
- **brief** writes one cited brief on the technologies that will reshape a domain by a year. The agent scans the research, maps related technologies and organisations, adds recent Signals briefs, checks the timing against Hindsight, and links every claim.
- **prospect-brief** drafts a sample briefing for one prospect before any call. The agent reads the lead in Starlings, proposes two or three themes in the prospect's own words for the owner to confirm, runs the brief, checks every source link, and writes the draft with the analyst sections empty. It sends nothing. It needs a Starlings connector.
- **signal-charts** discovers, corroborates, dates, and renders empirical tech and AI charts from primary sources (Our World in Data, Epoch AI, IEA, IFR, Stanford HAI) into Envisioning house-style SVGs backed by CSV data, exposed on envisioning.com/charts and envisioning.com/mcp.

The agent pulls data from Envisioning's open research: thousands of technologies with readiness scores, a technology vocabulary, and Hindsight, a dataset of published forecasts graded against what happened. It cites envisioning.com permalinks for everything it uses from us.

The skills are free and public.

## What is in the repository

- `skills/foresight/SKILL.md`: the method as steps an agent follows.
- `skills/foresight/references/`: the full method with its sources, data sources and citation rules, scan types, the Hindsight check, the output format, and short definitions.
- `skills/forecast-check/SKILL.md`: the forecast check as steps an agent follows.
- `skills/brief/SKILL.md`: the brief as steps an agent follows.
- `skills/prospect-brief/SKILL.md`: the sample briefing for a prospect as steps an agent follows.
- `.claude-plugin/`: the Claude Code plugin and marketplace manifests.
- `.mcp.json`: the envisioning.com MCP server (`https://www.envisioning.com/mcp`, read-only, no sign-in).

## Install

### Claude Code

In a Claude Code session, run:

```
/plugin marketplace add envisioning/skills
/plugin install envisioning-foresight@envisioning
```

The plugin adds all four skills and connects the envisioning.com MCP server.

- Ask for a horizon scan, a technology radar or "what is next for" a field, and Claude uses the foresight skill. Call it directly with `/envisioning-foresight:foresight`.
- Ask "is this forecast credible?", "will X really happen by 2030?" or "how did past predictions about X turn out?", or paste a headline about the future, and Claude uses the forecast check. Call it directly with `/envisioning-foresight:forecast-check`, followed by the claim.
- Ask "brief me on the technologies that will reshape X by 2030", and Claude uses the brief. Call it directly with `/envisioning-foresight:brief`, followed by the domain and the year.
- Ask for a sample briefing for a prospect, and Claude uses the prospect brief. Call it directly with `/envisioning-foresight:prospect-brief`, followed by the lead.

### Claude.ai and the Claude desktop app

1. Download this repository and zip the `skills/foresight` folder, the `skills/forecast-check` folder, the `skills/brief` folder, the `skills/prospect-brief` folder, or any of them as separate zips.
2. In Claude, open Settings, then Capabilities, and upload each zip under Skills.
3. To give Claude the data tools too, add a custom connector with the URL `https://www.envisioning.com/mcp`.

### Other agents

All skills follow the Agent Skills format, so they work in any agent that supports that format. Copy the folders under `skills/` to wherever your agent loads skills from. Add `https://www.envisioning.com/mcp` as a remote MCP server (Streamable HTTP). If your agent has no MCP support, each skill tells it how to read the same data from https://www.envisioning.com/llms.txt and from Markdown versions of each page.

## Data the skill uses

- envisioning.com research hubs, technology library and vocabulary
- Hindsight: https://www.envisioning.com/hindsight and https://github.com/envisioning/hindsight
- The National Capability Benchmark: https://ncb.envisioning.com
- The methodology chapters: https://www.envisioning.com/methodology

To run scans continuously across many questions and models, Envisioning Signals runs the same method as a platform: https://signals.envisioning.com

## License

The skill text is CC BY 4.0. The code and configuration are MIT. See `NOTICE.md` and `LICENSE`.

Made by Envisioning, https://www.envisioning.com
