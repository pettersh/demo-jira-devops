# Demo 1: Jira fra Claude Code i VS Code (11 min)

**Poenget:** Claude Code henter saken, planlegger, koder og oppdaterer Jira i én flyt. [CLAUDE.md](../CLAUDE.md) styrer hvordan.

Demoen bruker saken [PSH-5 Legg til oppgave med validering](https://pettersh.atlassian.net/browse/PSH-5) under epicen [PSH-1 Oppgaveliste](https://pettersh.atlassian.net/browse/PSH-1). Kravene står i [specs/spec-oppgaveliste.md](../specs/spec-oppgaveliste.md).

## Før du starter

- [ ] Repoet er nullstilt til utgangspunktet for demoen.
- [ ] PSH-5 står i To Do og er tildelt deg.
- [ ] Atlassian-serveren er logget inn: `/mcp` → **atlassian** viser at den er tilkoblet.
- [ ] Jira-tavlen for PSH er åpen i en nettleserfane.

## Oppsett å vise (1 min, allerede gjort)

Atlassians MCP-server er en remote-server med OAuth. Den bruker brukerens egne tilganger. Med prosjekt-scope havner konfigurasjonen i [.mcp.json](../.mcp.json), og hele teamet får den når de kloner repoet:

```bash
claude mcp add --transport http --scope project atlassian https://mcp.atlassian.com/v2/mcp
```

Vis [.mcp.json](../.mcp.json) raskt på skjermen. Kjør deretter `/mcp` for å vise at serveren er logget inn.

## Agentinstruksjon: CLAUDE.md (1 min)

Vis [CLAUDE.md](../CLAUDE.md). Pek på tre ting:

- Hvilket Jira-nettsted og prosjekt agenten skal bruke (`PSH`).
- At agenten skal spørre før den oppretter, endrer, flytter eller sletter saker.
- At saksnøkkelen skal stå i branch-navn og commit-meldinger.

Si: «Dette er arbeidsreglene. MCP gir agenten verktøy, instruksjonene gir agenten rutiner.»

## Demoflyt (8 min)

### 1. Finn arbeid

```text
Hvilke saker i PSH er tildelt meg og ikke ferdige? Hva bør jeg ta først?
```

Vis at Claude ber om lov til å kalle et MCP-verktøy, og at den skriver JQL selv.

### 2. Les og planlegg

```text
Les PSH-5 og lag en plan for å løse den. Ikke skriv kode ennå.
```

Pek på at planen bygger på de fire akseptansekriteriene i saken.

### 3. Implementer

```text
Flytt PSH-5 til In Progress og gjennomfør planen.
```

Vis at branch-navnet og commit-meldingen inneholder `PSH-5`, slik CLAUDE.md sier.

### 4. Oppdater Jira

```text
Legg inn en kommentar i PSH-5 med oppsummering, og flytt den til In Review.
```

Claude skal spørre før statusendringen. Bytt til nettleseren og vis kommentaren og den nye statusen i Jira.

### 5. Bonus, hvis tid

```text
Jeg fant en bug: en lang tittel uten mellomrom brekker layouten. Opprett en bug i PSH med repro-steg.
```

Vis den nye bugen på tavlen.

## Poeng å si underveis

- Godkjenningsdialogene er en sikkerhetsmekanisme. Du ser hvert verktøykall før det skjer.
- OAuth betyr at agenten bare ser det du selv har tilgang til i Jira.
- Samme MCP-server virker også i GitHub Copilot og andre klienter.

## Hvis noe går galt

| Problem | Løsning på stedet |
|---|---|
| Innloggingen har gått ut | Kjør `/mcp`, velg **atlassian** og logg inn på nytt. |
| Agenten går i feil retning | Trykk Esc og gi en mer presis prompt. |
| Koden feiler eller tar for lang tid | Bytt til branchen med ferdig resultat og vis den. |
