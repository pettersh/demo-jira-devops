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

<!--
Talenotat (03–05): «MCP gir agenten verktøy, instruksjonene gir agenten rutiner.»

Demo 1 (05–16): Jira fra Claude Code, saken PSH-5. Hele skriptet: docs/demo-1-jira-claude-code.md
1. Vis oppsettet: .mcp.json og CLAUDE.md.
2. «Hvilke saker i PSH er tildelt meg? Les PSH-5 og lag en kort plan. Ikke skriv kode ennå.»
3. «Flytt PSH-5 til In Progress, gjennomfør planen og commit.»
4. «Legg inn en kort kommentar i PSH-5 om hva som er gjort, og flytt den til In Review.»

Demo 2 (16–27): Azure DevOps fra GitHub Copilot i VS Code, work item AB#4. Hele skriptet: docs/demo-2-devops-copilot.md
1. Vis oppsettet: .mcp.json og AGENTS.md.
2. «Hvilke work items er tildelt meg i Sprint 1? Les AB#4 og lag en kort plan. Ikke skriv kode ennå.»
3. «Sett AB#4 til Active, gjennomfør planen og commit.»
4. «Legg inn en kort kommentar i AB#4 om hva som er gjort, og sett den til Resolved.»
-->

---

## To filer er nok til å komme i gang

| | Claude Code | GitHub Copilot |
|---|---|---|
| MCP-konfigurasjon | `.mcp.json` på roten | Samme `.mcp.json` |
| Agentinstruksjoner | `CLAUDE.md` | `AGENTS.md` |
| Gjenbrukbare prompter | `.claude/commands/*.md` eller skills | `.github/prompts/*.prompt.md` |
| Godkjenning | Spør per verktøykall, kan forhåndsgodkjennes | Bekreft per verktøykall, kan forhåndsgodkjennes |
| JIRA (Atlassian Rovo MCP) | Ja | Ja |
| Azure DevOps | Lokal server | Remote eller lokal server |

**Start med lesetilgang.** La agenten finne og lese saker. Når dere stoler på flyten, kan dere la den skrive kommentarer og oppdatere status.

Spørsmål?

<!--
Talenotat (27–30): Vanlige spørsmål
- Ser AI-en data jeg ikke har tilgang til? Nei. Begge serverne bruker din egen pålogging og dine rettigheter.
- Virker det on-prem (Jira Data Center, Azure DevOps Server)? Serverne er laget for skyversjonene. Sjekk dokumentasjonen før du lover noe.
- Kan den endre ting uten at jeg merker det? Ikke med standardinnstillingene. Bruk skrivebeskyttet modus eller instruksjonen «spør før du endrer».
- Hvor deler vi oppsettet? Sjekk inn MCP-konfigurasjonen og instruksjonsfilene i repoet. Ikke sjekk inn tokens.
-->
