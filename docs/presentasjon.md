# JIRA og Azure DevOps i Claude Code og GitHub Copilot

Jobb med saker uten å forlate editoren

<!--
Talenotat (00–03): Introduser deg selv. Presentasjonen er 30 minutter, og omtrent 22 av dem er live-demo.
Begge demoene bruker dette repoet.
-->

---

## Slik henger det sammen

**Problemet:** Vi kopierer saker, akseptansekriterier og status fram og tilbake mellom Jira eller Azure DevOps og editoren.

**Løsningen:** Agenten i editoren henter og oppdaterer sakene selv, via MCP (Model Context Protocol).

```mermaid
flowchart LR
    U[Utvikler] --> A[Agent<br/>Claude Code / GitHub Copilot]
    I[Agentinstruksjoner<br/>CLAUDE.md / AGENTS.md] -. arbeidsregler .-> A
    A -- verktøykall --> M[MCP-server<br/>Atlassian / Azure DevOps]
    M --> S[(Jira / Azure DevOps)]
```

**To byggeklosser:**

| Byggekloss | Gir agenten | Fil |
|---|---|---|
| MCP-server | Verktøy: lese, søke, opprette og oppdatere saker | `.mcp.json` |
| Agentinstruksjoner | Arbeidsregler: prosjekt, navngiving, når den skal spørre | `CLAUDE.md` / `AGENTS.md` |

---

## To filer er nok til å komme i gang

| | Claude Code | GitHub Copilot |
|---|---|---|
| MCP-konfigurasjon | `.mcp.json` på roten | Samme `.mcp.json` |
| Agentinstruksjoner | `CLAUDE.md` | `AGENTS.md` |
| Godkjenning | Spør per verktøykall, kan forhåndsgodkjennes | Bekreft per verktøykall, kan forhåndsgodkjennes |
| JIRA (Atlassian Remote MCP) | ✅ | ✅ |
| Azure DevOps (Remote MCP) | ❌ | ✅ |
| Azure DevOps (Local MCP) | ✅ | ✅ |

**Start med lesetilgang.** La agenten finne og lese saker. Når dere stoler på flyten, kan dere la den skrive kommentarer og oppdatere status.
