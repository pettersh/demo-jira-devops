# Instruksjoner for GitHub Copilot + Azure DevOps

Demo-repo for å jobbe med DevOps fra GitHub Copilot.

## Språk

- Svar utelukkende på norsk
- Dokumentasjon SKAL skrives på norsk

## Tilkobling til DevOps

- Organisasjon: `pettersh`, prosjekt: `DEMO`, team: `DEMO Team`.
- Bruk Azure DevOps MCP-verktøyene for work items, iterasjoner og pull requests.
- Hvis Azure DevOps-serveren ikke er tilkoblet, be brukeren starte den fra MCP-visningen i VS Code og logge inn med Entra-kontoen.

## Arbeidsmåte

- Les akseptansekriteriene i et work item før du foreslår eller implementerer en løsning.
- Spør før du oppretter eller endrer work items, med mindre brukeren tydelig har bedt om det.
- Jobb kun på `main`. Ikke opprett nye brancher.
- Ta med work item-ID i commit-meldinger, for eksempel `AB#3`.

## Status for brukerhistorier

- Under planlegging beholdes `New`.
- Når implementeringen starter, sett status til `Active`.
- Når agenten har fullført planen og implementeringen, sett status til `Resolved` for gjennomgang og akseptansetest.
- Hvis gjennomgang eller test avdekker feil, sett status tilbake til `Active`.
- Når en brukerhistorie, oppgave eller bug settes til `Active`, tilordner du den til brukeren hvis den ikke er tilordnet noen.
- `Closed` settes manuelt av den som har godkjent akseptansetesten. `Removed` brukes kun når saken ikke lenger skal gjennomføres.
- Kontroller at overgangene er tillatt, og følg regelen om bekreftelse før statusendringer.

## Spesifikasjoner og planer

- Spesifikasjoner skal ligge i `specs/` og ha prefiks `spec-`.
- Brukerhistorier i spesifikasjonene skal også ligge i Azure DevOps.
- Brukerhistorier skal kun ha funksjonelle akseptansekriterier, maks fem per brukerhistorie.
- Planer skal kun ligge i repoet, i `plans/`, og ha prefiks `plan-`.