# demo-jira-devops

Demo-repo for å jobbe med Jira fra Claude Code.

## Jira-tilkobling

- Repoet har sin egen MCP-server, `atlassian`, definert i [.mcp.json](.mcp.json) (Atlassians offisielle server, `https://mcp.atlassian.com/v2/mcp`, OAuth).
- Bruk verktøyene fra `atlassian`-serveren (`mcp__atlassian__*`) for Jira og Confluence i dette repoet.
- Nettsted: `https://pettersh.atlassian.net`
- cloudId: `ae0e052e-8d53-453b-9c4e-cf79bcf9faf8`. Bruk den direkte i stedet for å kalle `getAccessibleAtlassianResources`.
- Jira-prosjekt: TODO, legg inn prosjektnøkkelen til prosjektet repoet hører til.

Hvis serveren sier at innloggingen mangler eller har utløpt, ber du brukeren kjøre `/mcp` og velge **atlassian** → **Authenticate**.

## Arbeidsmåte

- Spør før du oppretter, endrer, flytter eller sletter Jira-saker, med mindre brukeren tydelig har bedt om det.
- Ta med Jira-saksnøkkelen (f.eks. `ABC-123`) i branch-navn og commit-meldinger når arbeidet hører til en sak.
