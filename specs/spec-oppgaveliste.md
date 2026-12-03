# Kravspesifikasjon: Oppgaveliste

| | |
|---|---|
| Jira-epic | [PSH-1 Oppgaveliste](https://pettersh.atlassian.net/browse/PSH-1) |
| Azure DevOps-epic | [AB#1](https://dev.azure.com/pettersh/DEMO/_workitems/edit/1) |
| Status | Utkast |
| Sist oppdatert | 2026-12-03 |

## 1. Formål

Oppgaveliste er en enkel todo-app i nettleseren. Brukeren kan legge til oppgaver, markere dem som fullført, slette dem og filtrere listen. Oppgavene skal ligge der når brukeren kommer tilbake.

Appen er laget for å vise hvordan en AI-agent jobber med Jira-saker. Kravene er derfor små og avgrensede, og hvert krav peker på én Jira-sak.

## 2. Omfang

**Med i denne versjonen:**

- Legge til, fullføre og slette oppgaver.
- Filtrere listen på Alle, Aktive og Fullførte.
- Vise hvor mange oppgaver som gjenstår.
- Lagre oppgaver og valgt filter lokalt i nettleseren.
- Enhetstester for kjernelogikken.

**Ikke med:**

- Brukerkontoer, innlogging og deling mellom brukere.
- Lagring på en server eller synkronisering mellom enheter.
- Frister, prioritet, kategorier og redigering av en eksisterende oppgave.

### Teknisk løsning

- Appen består av én `index.html` med innebygd CSS og JavaScript, uten rammeverk eller backend.
- Appen kan åpnes direkte eller vises via en lokal statisk server.
- Oppgaver og valgt filter lagres i nettleserens `localStorage`. Direkte åpning og `localhost` bruker separat lagring.
- Enhetstester ligger i en separat testfil og er ikke nødvendig for å kjøre appen.

## 3. Funksjonelle krav

| ID | Krav | Jira | Azure DevOps |
|---|---|---|---|
| K1 | Legge til oppgave med validering | [PSH-5](https://pettersh.atlassian.net/browse/PSH-5) | [AB#3](https://dev.azure.com/pettersh/DEMO/_workitems/edit/3) |
| K2 | Markere oppgave som fullført | [PSH-6](https://pettersh.atlassian.net/browse/PSH-6) | [AB#4](https://dev.azure.com/pettersh/DEMO/_workitems/edit/4) |
| K3 | Slette oppgave | Ingen egen sak | |
| K4 | Lagre oppgaver mellom besøk | [PSH-7](https://pettersh.atlassian.net/browse/PSH-7) (bug) | |
| K5 | Filtrere oppgaver | [PSH-8](https://pettersh.atlassian.net/browse/PSH-8) | [AB#6](https://dev.azure.com/pettersh/DEMO/_workitems/edit/6) |
| K6 | Vise antall gjenstående oppgaver | [PSH-9](https://pettersh.atlassian.net/browse/PSH-9) (bug) | |

### K1: Legge til oppgave med validering

Som bruker vil jeg legge til en oppgave i listen, slik at jeg husker hva jeg skal gjøre.

**Akseptansekriterier:**

1. En tom tittel, eller en tittel med bare mellomrom, blir avvist. Brukeren ser feilmeldingen «Skriv inn en oppgave».
2. Mellomrom foran og bak i tittelen fjernes før oppgaven lagres.
3. Tittelen kan ha maks 100 tegn.
4. Feltet tømmes etter at oppgaven er lagt til.

### K2: Markere oppgave som fullført

Som bruker vil jeg markere en oppgave som fullført, slik at jeg ser hva som er gjort.

**Akseptansekriterier:**

1. Hver oppgave har en avkrysningsboks.
2. En fullført oppgave vises gjennomstreket.
3. Brukeren kan fjerne avkrysningen for å angre.

### K3: Slette oppgave

Som bruker vil jeg slette en oppgave, slik at listen bare viser det som er aktuelt.

**Akseptansekriterier:**

1. Hver oppgave har en sletteknapp.
2. Oppgaven forsvinner fra listen når brukeren trykker på knappen.

Dette kravet har ingen egen sak i Jira. PSH-9 forutsetter at sletting finnes.

### K4: Lagre oppgaver mellom besøk

Oppgavene skal ligge i listen når brukeren laster siden på nytt.

**Akseptansekriterier:**

1. Oppgaver lagres i nettleserens `localStorage`.
2. Når brukeren legger til «Kjøp melk» og laster siden på nytt (F5), ligger «Kjøp melk» fortsatt i listen.
3. Fullført-status lagres sammen med oppgaven.

PSH-7 beskriver feilen i dag: listen er tom etter at siden lastes på nytt.

### K5: Filtrere oppgaver

Som bruker vil jeg filtrere listen, slik at jeg bare ser oppgavene som er relevante nå.

**Akseptansekriterier:**

1. Tre knapper: Alle, Aktive og Fullførte.
2. Knappen for det aktive filteret er markert.
3. Valgt filter huskes når siden lastes på nytt.

### K6: Vise antall gjenstående oppgaver

Appen viser hvor mange oppgaver som ikke er fullført, for eksempel «2 igjen».

**Akseptansekriterier:**

1. Telleren viser antall oppgaver som ikke er fullført.
2. Telleren oppdateres når en oppgave legges til, fullføres, angres eller slettes.
3. Når brukeren legger til tre oppgaver og sletter én, viser telleren «2 igjen».

PSH-9 beskriver feilen i dag: telleren viser fortsatt «3 igjen» etter sletting.

## 4. Ikke-funksjonelle krav

| ID | Krav | Jira | Azure DevOps |
|---|---|---|---|
| IK1 | Appen kjører i nettleseren uten server. Det skal holde å åpne én HTML-fil. | | |
| IK2 | Appen virker i siste versjon av Chrome, Edge og Firefox. | | |
| IK3 | All tekst i grensesnittet er på norsk bokmål. | | |
| IK4 | Alle funksjoner kan brukes med tastatur. Enter legger til en oppgave. | | |
| IK5 | Kjernelogikken (legge til, validere, fullføre, slette og telle) har enhetstester. | [PSH-10](https://pettersh.atlassian.net/browse/PSH-10) | [AB#8](https://dev.azure.com/pettersh/DEMO/_workitems/edit/8) |

## 5. Åpne spørsmål

- Skal sletting (K3) ha en egen sak i Jira?
- Skal en lang tittel uten mellomrom brytes over flere linjer, eller kuttes med «…»? Dette blir bonusbugen i Demo 1.
- Hvilket testrammeverk skal PSH-10 bruke?
