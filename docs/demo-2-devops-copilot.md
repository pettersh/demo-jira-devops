# Demo 2: Azure DevOps fra GitHub Copilot i VS Code (11 min)

**Poenget:** Samme arbeidsflyt som i Demo 1, men med et annet verktøy og et annet system. Konseptene er de samme: en MCP-server og en instruksjonsfil.

> Plassholdere i `<vinkelparenteser>` og work item 1234 må byttes ut med verdier fra Azure DevOps-prosjektet som brukes i demoen.

## Før du starter

- [ ] Azure DevOps-prosjektet har en aktiv iterasjon, en user story med akseptansekriterier og en bug tildelt deg.
- [ ] Azure DevOps-serveren er startet fra MCP-visningen i VS Code og logget inn med Entra-kontoen.
- [ ] Copilot Chat står i Agent-modus.
- [ ] Boards i Azure DevOps er åpent i en nettleserfane.

## Oppsett å vise (1 min, allerede gjort)

Microsoft har en remote Azure DevOps MCP-server med Entra ID-pålogging. Den trenger bare noen få linjer i `.vscode/mcp.json`:

```json
{
  "servers": {
    "ado": {
      "type": "http",
      "url": "https://mcp.dev.azure.com/<organisasjon>",
      "headers": {
        "X-MCP-Toolsets": "wit,work,repos"
      }
    }
  }
}
```

`X-MCP-Toolsets` begrenser verktøyene til work items, iterasjoner og repoer, så agenten får færre og mer relevante verktøy. Med `"X-MCP-Readonly": "true"` kan du vise en trygg skrivebeskyttet modus.

Reserve, hvis remote-serveren ikke er tilgjengelig i organisasjonen (lokal server, krever Node.js 20+):

```json
{
  "inputs": [
    { "id": "ado_org", "type": "promptString", "description": "Azure DevOps-organisasjon" }
  ],
  "servers": {
    "ado": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@azure-devops/mcp", "${input:ado_org}"]
    }
  }
}
```

## Agentinstruksjon: .github/copilot-instructions.md (1 min)

```markdown
## Arbeid med Azure DevOps
- Organisasjon: <org>, prosjekt: <prosjekt>, team: <team>
- Bruk Azure DevOps MCP-verktøyene til work items, iterasjoner og pull requests.
- Les akseptansekriteriene i work item før du foreslår en løsning.
- Ta med work item-ID i commit-meldinger og PR-titler (f.eks. AB#1234).
- Spør meg før du oppretter eller endrer work items.
```

Pek på at dette er den samme typen regler som i CLAUDE.md fra Demo 1.

## Demoflyt (8 min, Copilot Chat i Agent-modus)

### 1. Vis verktøyene

Åpne verktøyvelgeren i chatten og vis Azure DevOps-verktøyene. Si: «Dette er det MCP-serveren gir Copilot.»

### 2. Finn arbeid

```text
Vis work items som er tildelt meg i nåværende iterasjon.
```

### 3. Les og planlegg

```text
Hent user story 1234 med akseptansekriterier, og foreslå en implementasjon i dette repoet.
```

### 4. Implementer

```text
Gjør endringen.
```

Vis at commit-meldingen inneholder work item-ID-en, slik instruksjonsfilen sier.

### 5. Oppdater Azure DevOps

```text
Opprett to tasks under 1234 for det som gjenstår, og legg inn en kommentar med hva som er gjort.
```

Copilot ber om bekreftelse før verktøykallet. Vis resultatet i Boards i nettleseren.

### 6. Bonus, hvis tid

```text
Hva er status på de siste pull requestene i repoet?
```

Du kan også vise en gjenbrukbar promptfil, `.github/prompts/ny-bug.prompt.md`, som kjøres med `/ny-bug` i chatten.

## Poeng å si underveis

- Copilot viser hvert verktøykall og ber om bekreftelse før det endrer noe.
- Begrens verktøyene med toolsets. Færre verktøy gir bedre valg og mindre kontekst.
- Den remote serveren støtter i dag VS Code og Visual Studio. Med Claude Code bruker du den lokale serveren.

## Hvis noe går galt

| Problem | Løsning på stedet |
|---|---|
| Innloggingen har gått ut | Start serveren på nytt fra MCP-visningen og logg inn. |
| Remote-serveren svarer ikke | Bytt til den lokale konfigurasjonen over. |
| Agenten går i feil retning | Trykk Stopp og gi en mer presis prompt. |
