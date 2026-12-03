# Demo 2: Azure DevOps fra GitHub Copilot (11 min)

**Poenget:** Samme flyt som i Demo 1, men med Copilot og Azure DevOps. Oppskriften er den samme: en MCP-server og en instruksjonsfil.

Work item er [AB#4 Marker oppgave som fullført](https://dev.azure.com/pettersh/DEMO/_workitems/edit/4) i prosjektet DEMO, Sprint 1.

## Før du starter

- [ ] AB#4 står i New.
- [ ] Azure DevOps-serveren er startet fra MCP-visningen i VS Code og logget inn.
- [ ] Copilot Chat står i Agent-modus.
- [ ] Sprint 1-tavlen i Azure DevOps er åpen i nettleseren.

## 1. Vis oppsettet (2 min)

Vis to ting:

- [.mcp.json](../.mcp.json) på roten kobler Copilot til Azure DevOps. Det er den samme fila som Claude Code bruker i Demo 1, og den har to Azure DevOps-servere:
  - `ado-remote` er Microsofts remote-server.
  - `ado-local` er den lokale serveren (`@azure-devops/mcp`).

- [AGENTS.md](../AGENTS.md) gir Copilot arbeidsregler: prosjekt `DEMO`, spør før endringer, work item-ID i commit-meldingen.

Si: «Samme oppskrift som i Demo 1, bare et annet verktøy.»

## 2. Finn og les work item (3 min)

```text
Hvilke work items er tildelt meg i Sprint 1? Les AB#4 og lag en kort plan. Ikke skriv kode ennå.
```

Vis at Copilot ber om bekreftelse før den kaller Azure DevOps, og at planen bygger på akseptansekriteriene.

## 3. Gjør jobben (4 min)

```text
Sett AB#4 til Active, gjennomfør planen og commit.
```

Vis at commit-meldingen inneholder `AB#4`.

## 4. Oppdater Azure DevOps (2 min)

```text
Legg inn en kort kommentar i AB#4 om hva som er gjort, og sett den til Resolved.
```

Bytt til nettleseren og vis kommentaren og den nye statusen på tavlen.

## Hvis noe går galt

| Problem | Løsning |
|---|---|
| Innloggingen har gått ut | Start serveren på nytt fra MCP-visningen og logg inn. |
| Remote-serveren svarer ikke | Bruk `ado-local` i [.mcp.json](../.mcp.json) i stedet. |
| Agenten går i feil retning | Trykk Stopp og gi en mer presis prompt. |
| Koden tar for lang tid | Hopp over steg 3 og gå rett til steg 4. |
