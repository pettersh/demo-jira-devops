# JIRA og Azure DevOps i Claude Code og GitHub Copilot

Dette er en introduksjon til hvordan du kan koble kodeagenten din til JIRA og Azure DevOps, slik at du kan jobbe med oppgaver, bugs og brukerhistorier rett fra Claude og Copilot. Jeg vil vise 2 eksempler på bruk av MCP servere og agent instruksjoner:

- Jobbe med **JIRA** fra **Claude Code** i Visual Studio Claude
- Jobbe med **Azure DevOps** fra **GitHub Copilot** i Visual Studio Claude

Agenten leser saker, planlegger, skriver kode og oppdaterer saken uten at du forlater VS Code.

ℹ️ Repoet er laget for demonstrasjon og er ikke ment for produksjon.

## To demoer

Begge demoene bruker samme oppskrift: en MCP-server som gir agenten tilgang til sakssystemet, og en instruksjonsfil med arbeidsregler.

| Demo | Agent | Sakssystem | Instruksjonsfil |
|---|---|---|---|
| [Demo 1](docs/demo-1-jira-claude-code.md) | Claude Code | Jira | [CLAUDE.md](CLAUDE.md) |
| [Demo 2](docs/demo-2-devops-copilot.md) | GitHub Copilot | Azure DevOps | [AGENTS.md](AGENTS.md) |

Kravene i begge demoene kommer fra samme spesifikasjon: [spec-oppgaveliste.md](specs/spec-oppgaveliste.md) for demo-appen Oppgaveliste.

- **Jira:** prosjektet `PSH`, under epicen [PSH-1 Oppgaveliste](https://pettersh.atlassian.net/browse/PSH-1).
- **Azure DevOps:** organisasjonen `pettersh`, prosjektet `DEMO`, under epicen [AB#1](https://dev.azure.com/pettersh/DEMO/_workitems/edit/1).

## Innhold

| Fil | Hva den gjør |
|---|---|
| [.mcp.json](.mcp.json) | Definerer MCP-serverne: `atlassian` for Jira, og `ado-remote` og `ado-local` for Azure DevOps. |
| [CLAUDE.md](CLAUDE.md) | Arbeidsregler for Claude Code: Jira-tilkobling, spesifikasjoner og planer, når agenten skal spørre først, og status og tilordning for saker. |
| [AGENTS.md](AGENTS.md) | Arbeidsregler for Copilot: Azure DevOps-tilkobling, spesifikasjoner og planer, når agenten skal spørre først, og status og tilordning for work items. |
| [specs/](specs/) | Kravspesifikasjoner med prefiks `spec-`. |
| [plans/](plans/) | Implementasjonsplaner med prefiks `plan-`. |
| [docs/presentasjon.md](docs/presentasjon.md) | Lysbildene til demoen, med talenotater. |
| [docs/demo-1-jira-claude-code.md](docs/demo-1-jira-claude-code.md) | Demoflyt 1: Jira fra Claude Code. |
| [docs/demo-2-devops-copilot.md](docs/demo-2-devops-copilot.md) | Demoflyt 2: Azure DevOps fra GitHub Copilot. |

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
