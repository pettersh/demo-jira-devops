# JIRA og Azure DevOps i Claude Code og GitHub Copilot

Dette er en introduksjon til hvordan du kan koble kodeagenten din til JIRA og Azure DevOps, slik at du kan jobbe med oppgaver, bugs og brukerhistorier rett fra Claude og Copilot. Jeg vil vise 2 eksempler på bruk av MCP servere og agent instruksjoner:

- Jobbe med **JIRA** fra **Claude Code** i Visual Studio Code
- Jobbe med **Azure DevOps** fra **GitHub Copilot** i Visual Studio Code

Agenten leser backloggen, oppretter og planlegger brukerhistorier og oppdaterer status, uten at du forlater VS Code.

ℹ️ Repoet er laget for demonstrasjon og er ikke ment for produksjon.

https://github.com/pettersh/demo-jira-devops

![QR-kode til https://github.com/pettersh/demo-jira-devops](docs/images/qr-pettersh-github.png)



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

| Byggekloss | Gir agenten | Fil |
|---|---|---|
| MCP-server | Verktøy: lese, søke, opprette og oppdatere saker | `.mcp.json` |
| Agentinstruksjoner | Arbeidsregler: prosjekt, navngiving, status, når den skal spørre | `CLAUDE.md` / `AGENTS.md` |

**Start med lesetilgang.** La agenten finne og lese saker. Når dere stoler på flyten, kan dere la den skrive kommentarer og oppdatere status.

## Claude Code og GitHub Copilot

| | Claude Code | GitHub Copilot |
|---|---|---|
| MCP-konfigurasjon | `.mcp.json` på roten | Samme `.mcp.json` |
| Agentinstruksjoner | `CLAUDE.md` | `AGENTS.md` |
| Godkjenning | Spør per verktøykall, kan forhåndsgodkjennes | Bekreft per verktøykall, kan forhåndsgodkjennes |
| JIRA (Atlassian Remote MCP) | ✅ | ✅ |
| Azure DevOps (Remote MCP) | ❌ | ✅ |
| Azure DevOps (Local MCP) | ✅ | ✅ |

## To demoer

| Demo | Agent | Sakssystem | Instruksjonsfil |
|---|---|---|---|
| [Demo 1](docs/demo-1-jira-claude-code.md) | Claude Code | Jira | [CLAUDE.md](CLAUDE.md) |
| [Demo 2](docs/demo-2-devops-copilot.md) | GitHub Copilot | Azure DevOps | [AGENTS.md](AGENTS.md) |

Begge demoene går gjennom de samme seks stegene: sette opp MCP, sette opp instruksjoner, lese backloggen, opprette brukerhistorier, planlegge en brukerhistorie og tilpasse statusoverganger.

Kravene kommer fra samme spesifikasjon: [spec-oppgaveliste.md](specs/spec-oppgaveliste.md) for demo-appen Oppgaveliste.

- **Jira:** prosjektet `PSH`, under epicen [PSH-1 Oppgaveliste](https://pettersh.atlassian.net/browse/PSH-1).
- **Azure DevOps:** organisasjonen `pettersh`, prosjektet `DEMO`, under epicen [AB#1](https://dev.azure.com/pettersh/DEMO/_workitems/edit/1).

## Innhold

| Fil | Hva den gjør |
|---|---|
| [.mcp.json](.mcp.json) | Definerer MCP-serverne: `atlassian` for Jira, og `ado-remote` og `ado-local` for Azure DevOps. |
| [CLAUDE.md](CLAUDE.md) | Arbeidsregler for Claude Code: språk, Jira-tilkobling, når agenten skal spørre først, status og tilordning for saker, og spesifikasjoner og planer. |
| [AGENTS.md](AGENTS.md) | Arbeidsregler for Copilot: Azure DevOps-tilkobling, når agenten skal spørre først, status og tilordning for work items, og spesifikasjoner og planer. |
| [specs/](specs/) | Kravspesifikasjoner med prefiks `spec-`. |
| [plans/](plans/) | Implementasjonsplaner med prefiks `plan-`. |
| [docs/demo-1-jira-claude-code.md](docs/demo-1-jira-claude-code.md) | Demomanus 1: Jira fra Claude Code. |
| [docs/demo-2-devops-copilot.md](docs/demo-2-devops-copilot.md) | Demomanus 2: Azure DevOps fra GitHub Copilot. |

## Kom i gang

### Demo 1: Jira med Claude Code

1. Åpne repoet i VS Code med Claude Code.
2. Kjør `/mcp`, velg **atlassian** og logg inn med Atlassian-kontoen din.
3. Spør for eksempel: «Hvilke saker i PSH er tildelt meg?»

### Demo 2: Azure DevOps med GitHub Copilot

1. Åpne repoet i VS Code med GitHub Copilot.
2. Start Azure DevOps-serveren fra MCP-visningen i VS Code, og logg inn med Entra-kontoen din. Bruk `ado-remote`. Hvis den ikke svarer, bruker du `ado-local`.
3. Sett Copilot Chat i Agent-modus.
4. Spør for eksempel: «Hvilke work items i DEMO er tildelt meg?»
