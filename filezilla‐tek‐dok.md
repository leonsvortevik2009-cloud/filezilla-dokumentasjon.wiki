# Filezilla dokumentasjon.

Denne siden er en enkel teknisk veiledning for nybegynnere som skal laste ned, installere og bruke **FileZilla Client**. FileZilla brukes til å koble til en server og overføre filer mellom datamaskinen og serveren.

## Sikker nedlasting

Det tryggeste er å laste ned FileZilla fra **FileZilla-prosjektets offisielle nettside**. Unngå tilfeldige nedlastingssider, siden disse kan tilby gamle eller uønskede versjoner.

1. Gå til [[FileZillas offisielle nedlastingsside](https://filezilla-project.org/download.php?platform=win64)](https://filezilla-project.org/download.php?platform=win64).
2. Velg riktig versjon for operativsystemet ditt.
3. Kontroller at du laster ned **FileZilla Client**, ikke FileZilla Server.
4. Start nedlastingen og vent til installasjonsfilen er ferdig lastet ned.

**Tips:** Last bare ned programmet fra den offisielle nettsiden. Hvis nettleseren viser en advarsel om filen, bør du kontrollere at adressen faktisk er `filezilla-project.org`.

![FileZilla brukergrensesnitt](https://commons.wikimedia.org/wiki/Special\:FilePath/FileZilla-3.0-en.png)

*Eksempel på FileZilla-grensesnitt. Bildet er fra Wikimedia Commons.*

For mer informasjon om programmet kan du besøke [[FileZilla-prosjektets nettside](https://filezilla-project.org/)](https://filezilla-project.org/).

## Installasjon

Når installasjonsfilen er lastet ned:

1. Finn installasjonsfilen i **Nedlastinger**.
2. Dobbeltklikk på filen for å starte installasjonen.
3. Les lisensvilkårene og velg **I Agree** dersom du godtar dem.
4. Følg instruksjonene i installasjonsveiviseren.
5. Velg ønskede innstillinger, eller behold standardinnstillingene.
6. Trykk **Install**.
7. Når installasjonen er ferdig, trykker du **Finish**.

**Merk:** Du trenger vanligvis administratorrettigheter for å installere programmer på en datamaskin.

Etter installasjonen kan du starte FileZilla fra Start-menyen eller fra en snarvei på skrivebordet.

![FileZilla installasjon](https://commons.wikimedia.org/wiki/Special\:FilePath/FileZilla_Client_3.7.4.1_Setup.png)

*Eksempel på installasjonsvindu for FileZilla Client.*

## Bruk – tilkobling og filoverføring

### Koble til en server

For å koble FileZilla til en server trenger du vanligvis:

* **Vert/server (Host):** adressen til serveren
* **Brukernavn:** brukernavnet du har fått av administratoren
* **Passord:** passordet til kontoen
* **Port:** portnummeret serveren bruker

Skriv inn informasjonen i feltene øverst i FileZilla-vinduet og trykk **Quickconnect**.

Ved en sikker forbindelse brukes ofte **SFTP**. Dersom serveradministratoren har oppgitt en bestemt tilkoblingsmetode eller port, skal du bruke disse opplysningene.

**Viktig:** Ikke del brukernavn eller passord med andre. Ved SFTP bør du kontrollere at du kobler til riktig server før du overfører filer.

### Overføre filer

Når tilkoblingen er opprettet, vises vanligvis to hovedområder:

* **Local site:** filer og mapper på din egen datamaskin.
* **Remote site:** filer og mapper på serveren.

For å laste opp en fil til serveren:

1. Finn filen i området **Local site**.
2. Finn mappen på serveren der filen skal plasseres.
3. Dra filen fra venstre side til høyre side.
4. Vent til overføringen er ferdig.
5. Kontroller at filen vises på serveren.

For å laste ned en fil fra serveren gjør du det motsatte: dra filen fra **Remote site** til ønsket mappe under **Local site**.

Hvis en overføring mislykkes, kan du kontrollere meldingen i området nederst i FileZilla. Kontroller spesielt **serveradresse, brukernavn, passord og port**.

### Nyttige lenker

* [[Offisiell FileZilla-nettside](https://filezilla-project.org/)](https://filezilla-project.org/)
* [[Last ned FileZilla Client](https://filezilla-project.org/download.php)](https://filezilla-project.org/download.php)
* [[FileZilla-bilder på Wikimedia Commons](https://commons.wikimedia.org/wiki/Category:English-language_screenshots_of_FileZilla)](https://commons.wikimedia.org/wiki/Category:English-language_screenshots_of_FileZilla)
