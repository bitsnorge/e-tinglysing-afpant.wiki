Kjøpekontrakt - hva skal banken spørre om?
	- Vet megler sitt orgnummer
	- Spørre på minimum en låntaker - eller en låntaker + registerenhet 
	- Meglersystem må håndtere at det finnes omsatt eiendom med flere kjøpere 

Hva hvis det er mer enn 1 match?
Hvis vi finner 2+ kjøpekontrakter så må vi sende en NACK om ikke unikt treff

Vi må splitte i 2 spor for kjøpekontrakten 
Bank må kunne spørre megler om å få kjøpekontrakten (RealEstatePurchaseContractRequest -> RealEstatePurchaseContract)
- Nack: hvis ukjent eiendom, ukjent låntaker, riktig eiendom men usolgt (prosjekt med forbehold)
- Ack: hvis riktig eiendom + er solgt - signert kjøpekontrakt behøver ikke være tilgjengelig enda

Megler må kunne sende kjøpekontrakten uoppfordret til kjøpers bank - vi trenger nye typer (RealEstatePurchaseContractPush -> RealEstatePurchaseContractProcessed) fra bank til megler som kan si noe om ack/nack.
- Nack: hvis ukjent lånesak eller ukjent finansieringsbevis - klarer ikke koble det til noe. 
- Ack: kjøpekontrakt mottatt

 

I prosjekt - usikker omsetning - selgers forbehold er løftet? 
Hva er praksis her hvis det skal innbetales før prosjektet er igangsatt?
	- Meglersystemet svarer med NACK hvis det mangler omsetning 


Hvis banken spør og får kun strukturerte (meta)data men ingen signert kjøpekontrakt (PDF/Pades/SDO) i retur så må de polle på nytt eller håndtere det som at de ikke har fått kontrakten (versjon 1).
Versjon 2 er at meglersystemet sender signert kjøpekontrakt til de bankene som har spurt om den så snart den foreligger på oppdraget.



Hvordan håndterer man mismatch mellom strukturert informasjon og scannet pdf? Hvis megler redigerer direkte i pdf'en. 
- brukeropplæring - tydeliggjøring av ansvar for oversendelse av strukturert informasjon fra fagsystemet versus ustrukturert informasjon (påtegning, utstrekinger, endring med penn på papir) i innscannet PDF.

----------------------------------------------------------------------------

Saldoforespørsel / restgjeld

- Splitte i to typer forespørsler: en hvor avsender vet som minimum registerenheten (RealestateRemainingDebtRequest) - megler->bank
- en annen hvor avsender vet som minimum lånenummer (LoanRemainingDebtRequest) - bank -> bank.

- Kan oppgi ett eller flere pantedokuments tinglystdato, dokumentnummer for å avhjelpe ved eventuell manuell behandling (varme hender - rendring på skjerm i xslt/html).

Hvis man skal oppgi detaljer om pantedokument: må være tilstrekkelig å oppgi kun tinglystdato, dokumentnummer og beløp som tilhører kreditoren.

En bank som ikke kan besvare saldoforespørsel elektronisk skal heller ikke ha dette som capability. 
En bank som må håndtere en forespørsel med manuell behandling, men som ikke kan sende strukturert svar må NACK'e umiddelbart.

Saldoforespørsel bør ikke ha med pantefrafall-detaljer - det håndteres i pantefrafall-dokumentet.

Hva er den mest signifikante informasjonsbæreren? Pantedokument + dagboknummer? Eller registerenheten?


 ----------------------------------------------------------------------------
 
I forhold til capabilities - når man svarer på en capability så gjelder det et meldingspar (request/response og/eller <type>+<type>Processed)