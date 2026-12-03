# demo-jira-devops

Et demo-repo som viser hvordan en AI-agent kan jobbe med Jira og Azure DevOps rett fra editoren. Agenten leser saker, planlegger, skriver kode og oppdaterer saken uten at du forlater VS Code.

Repoet er laget for demonstrasjon og er ikke ment for produksjon.

## Innhold

| Fil | Hva den gjør |
|---|---|
| [.mcp.json](.mcp.json) | Kobler Claude Code til Atlassians MCP-server, slik at agenten får Jira-verktøy. |
| [CLAUDE.md](CLAUDE.md) | Arbeidsregler for agenten: hvilket Jira-prosjekt den skal bruke, og når den skal spørre først. |
| [specs/](specs/) | Kravspesifikasjoner, for eksempel [spec-oppgaveliste.md](specs/spec-oppgaveliste.md) for demo-appen Oppgaveliste. |
| [plans/](plans/) | Implementasjonsplaner. |
| [docs/presentasjon.md](docs/presentasjon.md) | Lysbildene til demoen, med talenotater. |
| [docs/demo-1-jira-claude-code.md](docs/demo-1-jira-claude-code.md) | Demoflyt 1: Jira fra Claude Code. |
| [docs/demo-2-devops-copilot.md](docs/demo-2-devops-copilot.md) | Demoflyt 2: Azure DevOps fra GitHub Copilot. |

Sakene ligger i Jira-prosjektet `PSH`, under epicen [PSH-1 Oppgaveliste](https://pettersh.atlassian.net/browse/PSH-1).

## Kom i gang

1. Åpne repoet i VS Code med Claude Code.
2. Kjør `/mcp`, velg **atlassian** og logg inn med Atlassian-kontoen din.
3. Spør for eksempel: «Hvilke saker i PSH er tildelt meg?»
