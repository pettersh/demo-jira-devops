# Kravspesifikasjon: Oppgaveliste

| | |
|---|---|
| Jira-epic | [PSH-1 Oppgaveliste](https://pettersh.atlassian.net/browse/PSH-1) |
| Azure DevOps-epic | [AB#1](https://dev.azure.com/pettersh/DEMO/_workitems/edit/1) |
| Status | Utkast |
| Sist oppdatert | 2026-12-03 |

## 1. Formål

Oppgaveliste er en enkel todo-app i nettleseren. Brukeren kan legge til oppgaver, markere dem som fullført og filtrere listen. Oppgavene skal ligge der når brukeren kommer tilbake.

Appen er laget for å vise hvordan en AI-agent jobber med Jira-saker. Kravene er derfor små og avgrensede, og hvert krav peker på én Jira-sak.

## 2. Omfang

**Med i denne versjonen:**

- Legge til og fullføre oppgaver.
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

| ID | Brukerhistorie | Jira | Azure DevOps |
|---|---|---|---|
| K1 | Som bruker vil jeg legge til oppgaver, slik at jeg husker hva jeg skal gjøre. | [PSH-5](https://pettersh.atlassian.net/browse/PSH-5) | [AB#3](https://dev.azure.com/pettersh/DEMO/_workitems/edit/3) |
| K2 | Som bruker vil jeg markere oppgaver som fullførte, slik at jeg ser hva jeg har gjort. | [PSH-6](https://pettersh.atlassian.net/browse/PSH-6) | [AB#4](https://dev.azure.com/pettersh/DEMO/_workitems/edit/4) |
| K3 | Som bruker vil jeg at oppgavene mine skal være lagret, slik at de fortsatt vises når jeg kommer tilbake. | | |
| K4 | Som bruker vil jeg filtrere oppgavene, slik at jeg enkelt finner dem jeg vil se. | [PSH-8](https://pettersh.atlassian.net/browse/PSH-8) | [AB#6](https://dev.azure.com/pettersh/DEMO/_workitems/edit/6) |
| K5 | Som bruker vil jeg se hvor mange oppgaver som gjenstår, slik at jeg vet hvor mye jeg har igjen. | | |

### K1: Som bruker vil jeg legge til oppgaver, slik at jeg husker hva jeg skal gjøre.

Som bruker vil jeg legge til oppgaver, slik at jeg husker hva jeg skal gjøre.

**Akseptansekriterier:**

```gherkin
# language: no
Egenskap: Legge til oppgaver

  Scenario: Avvise tom tittel
    Gitt at tittelen er tom eller bare inneholder mellomrom
    Når brukeren prøver å legge til oppgaven
    Så vises «Skriv inn en oppgave»

  Scenario: Fjerne mellomrom rundt tittelen
    Gitt tittelen «  Kjøp melk  »
    Når brukeren legger til oppgaven
    Så lagres tittelen som «Kjøp melk»

  Scenario: Begrense tittellengden
    Gitt en tittel på over 100 tegn
    Når brukeren prøver å legge til oppgaven
    Så blir oppgaven avvist

  Scenario: Tømme feltet etter lagring
    Gitt en gyldig tittel
    Når brukeren legger til oppgaven
    Så tømmes feltet
```

### K2: Som bruker vil jeg markere oppgaver som fullførte, slik at jeg ser hva jeg har gjort.

Som bruker vil jeg markere oppgaver som fullførte, slik at jeg ser hva jeg har gjort.

**Akseptansekriterier:**

```gherkin
# language: no
Egenskap: Fullføre oppgaver

  Scenario: Vise avkrysningsboks
    Gitt en oppgave i listen
    Når oppgaven vises
    Så har den en avkrysningsboks

  Scenario: Vise fullført oppgave gjennomstreket
    Gitt en oppgave i listen
    Når brukeren markerer den som fullført
    Så vises den gjennomstreket

  Scenario: Angre fullføring
    Gitt en fullført oppgave
    Når brukeren fjerner avkrysningen
    Så vises oppgaven som aktiv
```

### K3: Som bruker vil jeg at oppgavene mine skal være lagret, slik at de fortsatt vises når jeg kommer tilbake.

Som bruker vil jeg at oppgavene mine skal være lagret, slik at de fortsatt vises når jeg kommer tilbake.

**Akseptansekriterier:**

```gherkin
# language: no
Egenskap: Lagre oppgaver mellom besøk

  Scenario: Lagre oppgaver lokalt
    Gitt en oppgave som legges til
    Når oppgaven lagres
    Så lagres den i nettleserens `localStorage`

  Scenario: Beholde oppgaver etter omlasting
    Gitt at «Kjøp melk» er lagt til
    Når brukeren laster siden på nytt
    Så vises «Kjøp melk» fortsatt

  Scenario: Beholde fullført-status
    Gitt en fullført oppgave
    Når brukeren laster siden på nytt
    Så er oppgaven fortsatt fullført
```

PSH-7 beskriver feilen i dag: listen er tom etter at siden lastes på nytt.

### K4: Som bruker vil jeg filtrere oppgavene, slik at jeg enkelt finner dem jeg vil se.

Som bruker vil jeg filtrere oppgavene, slik at jeg enkelt finner dem jeg vil se.

**Akseptansekriterier:**

```gherkin
# language: no
Egenskap: Filtrere oppgaver

  Scenario: Vise filtervalg
    Gitt at brukeren åpner oppgavelisten
    Når filtervalgene vises
    Så finnes Alle, Aktive og Fullførte

  Scenario: Markere aktivt filter
    Gitt filtervalgene
    Når brukeren velger et filter
    Så markeres det valgte filteret

  Scenario: Huske valgt filter
    Gitt at brukeren har valgt et filter
    Når siden lastes på nytt
    Så er det samme filteret valgt
```

### K5: Som bruker vil jeg se hvor mange oppgaver som gjenstår, slik at jeg vet hvor mye jeg har igjen.

Som bruker vil jeg se hvor mange oppgaver som gjenstår, slik at jeg vet hvor mye jeg har igjen.

**Akseptansekriterier:**

```gherkin
# language: no
Egenskap: Vise antall gjenstående oppgaver

  Scenario: Vise antall aktive oppgaver
    Gitt oppgaver med ulik fullført-status
    Når telleren vises
    Så viser den antall oppgaver som ikke er fullført

  Scenario: Oppdatere telleren
    Gitt oppgaver i listen
    Når en oppgave legges til, fullføres eller angres
    Så oppdateres telleren

  Scenario: Vise oppdatert antall etter fullføring
    Gitt tre aktive oppgaver
    Når brukeren fullfører én
    Så viser telleren «2 igjen»
```

PSH-9 beskriver feilen i dag: telleren viser fortsatt «3 igjen» etter sletting.

## 4. Ikke-funksjonelle krav

| ID | Krav | Jira | Azure DevOps |
|---|---|---|---|
| IK1 | Appen kjører i nettleseren uten server. Det skal holde å åpne én HTML-fil. | | |
| IK2 | Appen virker i siste versjon av Chrome, Edge og Firefox. | | |
| IK3 | All tekst i grensesnittet er på norsk bokmål. | | |
| IK4 | Alle funksjoner kan brukes med tastatur. Enter legger til en oppgave. | | |
| IK5 | Kjernelogikken (legge til, validere, fullføre og telle) har enhetstester. | [PSH-10](https://pettersh.atlassian.net/browse/PSH-10) | [AB#8](https://dev.azure.com/pettersh/DEMO/_workitems/edit/8) |

## 5. Åpne spørsmål

- Skal sletting tas med i en senere versjon og få en egen sak i Jira?
- Skal en lang tittel uten mellomrom brytes over flere linjer, eller kuttes med «…»? Dette blir bonusbugen i Demo 1.
- Hvilket testrammeverk skal PSH-10 bruke?
