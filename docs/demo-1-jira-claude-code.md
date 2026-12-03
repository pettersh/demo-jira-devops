# Demo 1: Jira fra Claude Code (11 min)

**Poenget:** Claude Code henter saken, koder og oppdaterer Jira, uten at du forlater VS Code.

Saken er [PSH-5 Legg til oppgave med validering](https://pettersh.atlassian.net/browse/PSH-5).

## Før du starter

- [ ] PSH-5 står i To Do.
- [ ] `/mcp` viser at **atlassian** er tilkoblet.
- [ ] Jira-tavlen for PSH er åpen i nettleseren.

## 1. Vis oppsettet (2 min)

Vis to filer:

- [.mcp.json](../.mcp.json) gir Claude verktøy for Jira.
- [CLAUDE.md](../CLAUDE.md) gir Claude arbeidsregler: prosjekt `PSH`, spør før endringer, saksnøkkel i commit-meldingen.

Si: «MCP gir agenten verktøy, instruksjonene gir agenten rutiner.»

## 2. Finn og les saken (3 min)

```text
Hvilke saker i PSH er tildelt meg? Les PSH-5 og lag en kort plan. Ikke skriv kode ennå.
```

Vis at Claude ber om lov før den kaller Jira, og at planen bygger på akseptansekriteriene i saken.

## 3. Gjør jobben (4 min)

```text
Flytt PSH-5 til In Progress, gjennomfør planen og commit.
```

Vis at commit-meldingen starter med `PSH-5`.

## 4. Oppdater Jira (2 min)

```text
Legg inn en kort kommentar i PSH-5 om hva som er gjort, og flytt den til In Review.
```

Bytt til nettleseren og vis kommentaren og den nye statusen.

## Hvis noe går galt

| Problem | Løsning |
|---|---|
| Innloggingen har gått ut | Kjør `/mcp`, velg **atlassian** og logg inn på nytt. |
| Agenten går i feil retning | Trykk Esc og gi en mer presis prompt. |
| Koden tar for lang tid | Hopp over steg 3 og gå rett til steg 4. |
