# Arbeid med Azure DevOps

## Spesifikasjoner og planer

- Spesifikasjoner skal ligge i `specs/` og ha prefiks `spec-`.
- Brukerhistorier i spesifikasjonene skal også ligge i Azure DevOps.
- Brukerhistorier skal kun ha funksjonelle akseptansekriterier, maks fem per brukerhistorie, skrevet i Gherkin-format (Given–When–Then).
- Planer skal kun ligge i repoet, i `plans/`, og ha prefiks `plan-`.

## Tilkobling

- Organisasjon: `pettersh`, prosjekt: `DEMO`, team: `DEMO Team`.
- Bruk Azure DevOps MCP-verktøyene for work items, iterasjoner og pull requests.
- Hvis Azure DevOps-serveren ikke er tilkoblet, be brukeren starte den fra MCP-visningen i VS Code og logge inn med Entra-kontoen.

## Arbeidsmåte

- Les akseptansekriteriene i et work item før du foreslår eller implementerer en løsning.
- Spør før du oppretter eller endrer work items, med mindre brukeren tydelig har bedt om det.
- Jobb kun på `main`. Ikke opprett nye brancher.
- Ta med work item-ID i commit-meldinger, for eksempel `AB#3`.
