# Demo 1: Jira fra Claude Code (15 min)

**Poenget:** Med én MCP-server og én instruksjonsfil kan Claude Code lese backloggen, opprette og planlegge brukerhistorier og følge teamets statusregler i Jira, uten at du forlater VS Code.

MCP-oppsettet og instruksjonene ligger allerede i repoet. I steg 1, 2 og 6 viser du filene og forteller hvordan du har satt dem opp. I steg 3–5 og på slutten av steg 6 jobber Claude live mot Jira.

## Før du starter

- [ ] `/mcp` viser at **atlassian** er tilkoblet.
- [ ] [plans/](../plans/) er tom.
- [ ] [PSH-5](https://pettersh.atlassian.net/browse/PSH-5) står i To Do og er ikke tilordnet noen.
- [ ] K3 og K5 i [spec-oppgaveliste.md](../specs/spec-oppgaveliste.md) har ingen brukerhistorier i Jira.
- [ ] Jira-tavlen for PSH er åpen i nettleseren.

## 1. Sett opp MCP (2 min)

Vis [.mcp.json](../.mcp.json), og fortell at serveren ble lagt til med denne kommandoen:

```text
claude mcp add --transport http --scope project atlassian https://mcp.atlassian.com/v2/mcp
```

Fila ligger i repoet, så hele teamet får samme oppsett. Kjør `/mcp` og vis at **atlassian** er tilkoblet. Fortell at innloggingen skjer med **Authenticate** og Atlassian-kontoen.

Si: «MCP gir agenten verktøy.»

## 2. Sett opp instruksjoner for prosjektet (2 min)

Vis [CLAUDE.md](../CLAUDE.md), og gå gjennom seksjonene:

- **Tilkobling til Jira:** nettsted, cloudId og prosjekt `PSH`.
- **Arbeidsmåte:** spør før endringer i Jira, jobb kun på `main`, saksnøkkel i commit-meldingen.
- **Spesifikasjoner og planer:** hvor de ligger, og at brukerhistorier skal ha maks fem funksjonelle akseptansekriterier.

Fortell at du har bygd opp fila steg for steg ved å be Claude legge inn nye regler etter hvert.

Si: «Instruksjonene gir agenten rutiner.»

## 3. Les backloggen og finn mine saker (2 min)

```text
Hvilke saker i PSH er tildelt meg? Vis også hva som ligger i backloggen under PSH-1.
```

Vis at Claude ber om lov før den kaller Jira, og at svaret kommer rett fra Jira.

## 4. Opprett nye brukerhistorier (3 min)

```text
Les @specs/spec-oppgaveliste.md. K3 og K5 mangler brukerhistorier i Jira. Opprett dem under PSH-1 med tittel fra tabellen i kapittel 3 og akseptansekriteriene fra spesifikasjonen. Legg deretter inn lenkene i tabellen.
```

Vis at Claude ber om bekreftelse før den oppretter sakene. Bytt til nettleseren og vis de nye sakene under epicen.

## 5. Planlegg en brukerhistorie (3 min)

```text
Les PSH-5 og lag en plan i plans/. Ikke skriv kode ennå.
```

Vis at planen bygger på akseptansekriteriene i saken, og at den ligger i repoet, ikke i Jira.

## 6. Tilpass arbeidsmåte og statusoverganger (3 min)

Vis seksjonen **Status for brukerhistorier** i [CLAUDE.md](../CLAUDE.md): To Do under planlegging, In Progress når implementeringen starter, In Review når den er fullført, og Done settes manuelt. Pek på regelen om at en sak som settes til In Progress, tilordnes brukeren hvis den ikke er tilordnet noen.

Fortell at regelen kom til ved å be Claude om det, for eksempel:

```text
Når en brukerhistorie, oppgave eller bug settes til In Progress, skal den tilordnes meg hvis den ikke er tilordnet noen. Legg det inn i CLAUDE.md.
```

Vis så at Claude følger regelen:

```text
Start arbeidet med PSH-5. Oppdater Jira etter reglene i CLAUDE.md, men ikke skriv kode ennå.
```

Bytt til nettleseren og vis at PSH-5 står i In Progress og er tilordnet deg.

Si: «Teamets rutiner står i én fil i repoet, og agenten følger dem.»

## Etter demoen

Hvis du skal kjøre demoen på nytt:

- Fjern planen fra [plans/](../plans/) og lenkene til K3 og K5 fra spesifikasjonen.
- Slett brukerhistoriene for K3 og K5 i Jira.
- Sett PSH-5 tilbake til To Do, og fjern tilordningen.

## Hvis noe går galt

| Problem | Løsning |
|---|---|
| `atlassian` vises ikke i `/mcp` | Start Claude Code-økten på nytt. |
| Innloggingen har gått ut | Kjør `/mcp`, velg **atlassian** og logg inn på nytt. |
| Agenten går i feil retning | Trykk Esc og gi en mer presis prompt. |
