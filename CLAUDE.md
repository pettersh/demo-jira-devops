# Instruksjoner for Claude Code + Jira

Demo-repo for å jobbe med Jira fra Claude Code.

## Språk

- Svar utelukkende på norsk
- Dokumentasjon SKAL skrives på norsk

## Tilkobling til Jira

- Repoet har sin egen MCP-server, `atlassian`, definert i [.mcp.json](.mcp.json) (Atlassians offisielle server, `https://mcp.atlassian.com/v2/mcp`, OAuth).
- Bruk verktøyene fra `atlassian`-serveren (`mcp__atlassian__*`) for Jira i dette repoet.
- Nettsted: `https://pettersh.atlassian.net`
- cloudId: `ae0e052e-8d53-453b-9c4e-cf79bcf9faf8`. Bruk den direkte i stedet for å kalle `getAccessibleAtlassianResources`.
- Jira-prosjekt: `PSH`

Hvis serveren sier at innloggingen mangler eller har utløpt, ber du brukeren kjøre `/mcp` og velge **atlassian** → **Authenticate**.

## Arbeidsmåte

- Spør før du oppretter, endrer, flytter eller sletter Jira-saker, med mindre brukeren tydelig har bedt om det.
- Jobb kun på `main`. Ikke opprett nye brancher.
- Ta med Jira-saksnøkkelen (f.eks. `PSH-5`) i commit-meldinger når arbeidet hører til en sak.

## Status for brukerhistorier

- Under planlegging beholdes `To Do`.
- Når implementeringen starter, sett status til `In Progress`.
- Når agenten har fullført planen og implementeringen, sett status til `In Review` for gjennomgang og akseptansetest.
- Hvis gjennomgang eller test avdekker feil, sett status tilbake til `In Progress`.
- Når en brukerhistorie, oppgave eller bug settes til `In Progress`, tilordner du den til brukeren hvis den ikke er tilordnet noen.
- `Done` settes manuelt av den som har godkjent akseptansetesten.
- Kontroller at overgangene er tillatt, og følg regelen om bekreftelse før statusendringer.

## Spesifikasjoner og planer

- Spesifikasjoner skal ligge i `specs/` og ha prefiks `spec-`.
- Brukerhistorier i spesifikasjonene skal også ligge i Jira.
- Brukerhistorier skal kun ha funksjonelle akseptansekriterier, maks fem per brukerhistorie.
- Planer skal kun ligge i repoet, i `plans/`, og ha prefiks `plan-`.