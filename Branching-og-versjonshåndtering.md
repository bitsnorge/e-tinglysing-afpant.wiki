**Ansvarlig:** *Bits AS,* Kristoffer Holm - [kristoffer.holm@bits.no](mailto:kristoffer.holm@bits.no)

**Sist oppdatert:** *18.02.2022*

## Versjonstall
I løsningen så benyttes det tre siffer i versjonstallet, de tre versjonstallene(i rekkefølge 1.2.3) skal endres når:

1. "Breaking changes": Endringer som kommer til å forårsake inkompatibilitet mellom denne og tidligere versjoner.
2. Endringer som legger til ny funksjonalitet eller som inneholder signifikante endringer som ikke medfører inkompatibilitet med tidligere versjoner.
3. Små endringer, som f.eks retting av feil eller tydeliggjøring av dokumentasjonen. Slike endringer skal heller ikke forårsake inkompatibilitet med tidligere versjoner.

## Branching
Branching skal foregå slik at "Master" fungerer som "samlings"-brancher der alle endringer kombineres fra andre brancher.

### Endringer
Når en endring er planlagt skal endringen gjennomføres i en annen branch som branches ut av master.
Når endringen i denne branchen er ferdigstilt skal den merges inn i master ved bruk av Pull-Requests.

### Navngiving
Brancher skal navngis etter endringen som skal gjennomføres i de. For at branchens endring ummidelbart tyderligjøres anbefales det å benytte felles navn-konvensjon for dette.
Navnet til branchen skal begynne med en kategori, som beskriver hva slags endring det er snakk om:
 - "feature": Dette er en branch som skal legge til ny funksjonalitet i løsningen
 - "fix": Dette er en branch som skal rette en feil
 - "doc": Dette er en branch som kun skal endre tekst i dokumentasjonen, f.eks teksten i Markdown filer
 - "wip": Dette er en branch som er ment til å eksistere over lengere tid for å utarbeide større endringer

Kategorien skal avsluttes med en "/" og skal følges med navnet på branchen. Navnet bør beskrive mer nøyaktig hva branchen skal gjøre.
Fra dette ender man opp med navn som f.eks:
```
wip/sikkerhet-ved-mellomfinansiering
```

### Merging
Når en endring i en branch er ferdigstilt kan den merges med Master. Dette gjøres via en pull-request i GitHub.
Når Pull-Requesten opprettes skal man sette alle som man ønsker skal se igjennom endringen som en reviewer.
I alle Pull-Requests skal også prosjektleder inkluderes, og det er Bits som har ansvaret for å merge branchen inn i master og oppdatere med ny release. 

## Versjonering og Release
Når alle endringer som er planlagt for en ny release er tilstede i Master skal en ny release publiseres, dvs at hver gang det har skjedd en endring i Master skal dette føre til en ny release. Dette gjøres via GitHubs Release tag system.
Alle releaser vil være tilstede i Master, men release taggen vil gjøre det mulig å hente og inspisere tidligere versjoner.
Det er Bits som er ansvarlig for å publisere nye releaser, og dette vil gjøres som en del av Mergingen av brancher.
Med release-tag systemet kan man navigere tilbake til hvilken som helst release ved å benytte URLen:
```
https://github.com/bitsnorge/e-tinglysing-afpant/tree/{Versjonstall}
```
Der "{versjonstall}" erstattes med versjonen man ønsker å hente, f.eks: [https://github.com/bitsnorge/e-tinglysing-afpant/tree/1.0.0](https://github.com/bitsnorge/e-tinglysing-afpant/tree/1.0.0)