# Demo 2: Azure DevOps fra GitHub Copilot (15 min)

**Poenget:** Samme flyt som i Demo 1, men med Copilot og Azure DevOps. Oppskriften er den samme: én MCP-server og én instruksjonsfil. Copilot kan da lese backloggen, opprette og planlegge brukerhistorier og følge teamets statusregler i Azure DevOps, uten at du forlater VS Code.

MCP-oppsettet og instruksjonene ligger allerede i repoet. I steg 1, 2 og 6 viser du filene og forteller hvordan du har satt dem opp. I steg 3–5 og på slutten av steg 6 jobber Copilot live mot Azure DevOps.

## Før du starter

- [ ] Azure DevOps-serveren er startet fra MCP-visningen i VS Code og logget inn.
- [ ] Copilot Chat står i Agent-modus.
- [ ] [plans/](../plans/) har ingen plan for AB#3.
- [ ] [AB#3](https://dev.azure.com/pettersh/DEMO/_workitems/edit/3) står i New og er ikke tilordnet noen.
- [ ] K3 og K5 i [spec-oppgaveliste.md](../specs/spec-oppgaveliste.md) har ingen brukerhistorier i Azure DevOps.
- [ ] Sprint 1-tavlen i Azure DevOps er åpen i nettleseren.

## 1. Sett opp MCP (2 min)

Vis [.mcp.json](../.mcp.json). Det er den samme fila som Claude Code bruker i Demo 1, og den har to Azure DevOps-servere:

- `ado-remote` er Microsofts remote-server. Headeren `X-MCP-Toolsets` begrenser verktøyene til work items (`wit`) og iterasjoner (`work`).
- `ado-local` er den lokale serveren (`@azure-devops/mcp`), som logger inn via Azure CLI.

Fila ligger i repoet, så hele teamet får samme oppsett. Vis i MCP-visningen i VS Code at serveren kjører. Fortell at innloggingen skjer med Entra-kontoen.

Si: «Samme oppskrift som i Demo 1, bare et annet verktøy.»

## 2. Sett opp instruksjoner for prosjektet (2 min)

Vis [AGENTS.md](../AGENTS.md), og gå gjennom seksjonene:

- **Tilkobling til DevOps:** organisasjon `pettersh`, prosjekt `DEMO` og team `DEMO Team`.
- **Arbeidsmåte:** les akseptansekriteriene først, spør før endringer i Azure DevOps, jobb kun på `main`, work item-ID i commit-meldingen.
- **Spesifikasjoner og planer:** hvor de ligger, og at brukerhistorier skal ha maks fem funksjonelle akseptansekriterier.

Fortell at Copilot leser AGENTS.md automatisk, på samme måte som Claude Code leser CLAUDE.md, og at du har bygd opp fila steg for steg ved å be Copilot legge inn nye regler etter hvert.

Si: «Instruksjonene gir agenten rutiner.»

## 3. Les backloggen og finn mine saker (2 min)

```text
Hvilke work items i DEMO er tildelt meg i Sprint 1? Vis også hva som ligger i backloggen under AB#1.
```

Vis at Copilot ber om bekreftelse før den kaller Azure DevOps, og at svaret kommer rett fra Azure DevOps.

## 4. Opprett nye brukerhistorier (3 min)

```text
Les #file:specs/spec-oppgaveliste.md. K3 og K5 mangler brukerhistorier i Azure DevOps. Opprett dem under AB#1 med tittel fra tabellen i kapittel 3 og akseptansekriteriene fra spesifikasjonen. Legg deretter inn lenkene i tabellen.
```

Vis at Copilot ber om bekreftelse før den oppretter work items. Bytt til nettleseren og vis de nye brukerhistoriene under epicen.

## 5. Planlegg en brukerhistorie (3 min)

```text
Les AB#3 og lag en plan i plans/. Ikke skriv kode ennå.
```

Vis at planen bygger på akseptansekriteriene i work item, og at den ligger i repoet, ikke i Azure DevOps.

## 6. Tilpass arbeidsmåte og statusoverganger (3 min)

Vis seksjonen **Status for brukerhistorier** i [AGENTS.md](../AGENTS.md): New under planlegging, Active når implementeringen starter, Resolved når den er fullført, og Closed settes manuelt. Pek på regelen om at et work item som settes til Active, tilordnes brukeren hvis det ikke er tilordnet noen.

Fortell at regelen kom til ved å be Copilot om det, for eksempel:

```text
Når en brukerhistorie, oppgave eller bug settes til Active, skal den tilordnes meg hvis den ikke er tilordnet noen. Legg det inn i AGENTS.md.
```

Vis så at Copilot følger regelen:

```text
Start arbeidet med AB#3. Oppdater Azure DevOps etter reglene i AGENTS.md, men ikke skriv kode ennå.
```

Bytt til nettleseren og vis at AB#3 står i Active og er tilordnet deg.

Si: «Teamets rutiner står i én fil i repoet, og agenten følger dem.»

## Etter demoen

Hvis du skal kjøre demoen på nytt:

- Fjern planen for AB#3 fra [plans/](../plans/) og Azure DevOps-lenkene til K3 og K5 fra spesifikasjonen.
- Slett brukerhistoriene for K3 og K5 i Azure DevOps.
- Sett AB#3 tilbake til New, og fjern tilordningen.

## Hvis noe går galt

| Problem | Løsning |
|---|---|
| Serveren vises ikke i MCP-visningen | Kjør **MCP: List Servers** fra kommandopaletten og start serveren. |
| Innloggingen har gått ut | Start serveren på nytt fra MCP-visningen og logg inn. |
| Remote-serveren svarer ikke | Bruk `ado-local` i [.mcp.json](../.mcp.json) i stedet. |
| Agenten går i feil retning | Trykk Stopp og gi en mer presis prompt. |
