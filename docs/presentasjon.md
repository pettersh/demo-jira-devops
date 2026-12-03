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
    I[Agentinstruksjoner<br/>CLAUDE.md / copilot-instructions.md] -. arbeidsregler .-> A
    A -- verktøykall --> M[MCP-server<br/>Atlassian / Azure DevOps]
    M --> S[(Jira / Azure DevOps)]
```

**To byggeklosser:**

| Byggekloss | Gir agenten | Fil |
|---|---|---|
| MCP-server | Verktøy: lese, søke, opprette og oppdatere saker | `.mcp.json` / `.vscode/mcp.json` |
| Agentinstruksjoner | Arbeidsregler: prosjekt, navngiving, når den skal spørre | `CLAUDE.md` / `.github/copilot-instructions.md` |

<!--
Talenotat (03–05): «MCP gir agenten verktøy, instruksjonene gir agenten rutiner.»

Demo 1 (05–16): Jira fra Claude Code. Saken er PSH-5 «Legg til oppgave med validering» under epicen PSH-1.
1. Finn arbeid: «Hvilke saker i PSH er tildelt meg og ikke ferdige? Hva bør jeg ta først?»
2. Les og planlegg: «Les PSH-5 og lag en plan for å løse den. Ikke skriv kode ennå.»
3. Implementer: «Flytt PSH-5 til In Progress og gjennomfør planen.»
4. Oppdater Jira: «Legg inn en kommentar i PSH-5 med oppsummering, og flytt den til In Review.»
5. Bonus: «Jeg fant en bug: en lang tittel uten mellomrom brekker layouten. Opprett en bug i PSH med repro-steg.»

Demo 2 (16–27): Azure DevOps fra GitHub Copilot, i Agent-modus.
1. Vis Azure DevOps-verktøyene i verktøyvelgeren.
2. Finn arbeid: «Vis work items som er tildelt meg i nåværende iterasjon.»
3. Les og planlegg: «Hent user story 1234 med akseptansekriterier, og foreslå en implementasjon i dette repoet.»
4. Implementer: «Gjør endringen.»
5. Oppdater Azure DevOps: «Opprett to tasks under 1234 for det som gjenstår, og legg inn en kommentar med hva som er gjort.»
-->

---

## To filer er nok til å komme i gang

| | Claude Code | GitHub Copilot |
|---|---|---|
| MCP-konfigurasjon | `.mcp.json` (via `claude mcp add --scope project`) | `.vscode/mcp.json` |
| Agentinstruksjoner | `CLAUDE.md` | `.github/copilot-instructions.md` |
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
