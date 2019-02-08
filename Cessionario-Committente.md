* # Dati Anagrafici Cessionario
(1,1) Dati fiscali e anagrafici del cessionario/committente<br>
`DatiAnagraficiCessionarioType datiAnagraficiCessionario = new DatiAnagraficiCessionarioType();`<br>

## ID Fiscale Cessionario<br>
(1,1) Numero di identificazione fiscale ai fini IVA<br>
`IdFiscaleType idFiscaleCessionario = new IdFiscaleType();`<br>
### ID Paese<br>
Sigla della nazione espressa secondo lo [standard ISO 3166-1 alpha-2 code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) <br>
String, 2<br>
`idFiscaleCessionario.setIdPaese("IT");`<br>
### ID Codice<br>
Codice identificativo fiscale<br>
String, 1-28<br>
`idFiscaleCessionario.setIdCodice("01234567890");`<br>
### Chiusura ID Fiscale Cessionario<br>
`datiAnagraficiCessionario.setIdFiscaleIVA(idFiscaleCessionario);`<br>

## Codice Fiscale<br>
Numero di Codice Fiscale<br>
String, 11-16<br>
`datiAnagraficiCessionario.setCodiceFiscale("01234567890");`<br>

## Anagrafica<br>
(1,1) Dati anagrafici identificativi del cessionario / committente<br>
`AnagraficaType anagraficaCessionario = new AnagraficaType();`<br>
### Denominazione<br>
Ditta, denominazione o ragione sociale<br>
Da valorizzare solo se non sono valorizzati gli elementi Nome e Cognome<br>
String, 1-80
`anagraficaCessionario.setDenominazione("Nome Cessionario Committente");`<br>
### Nome<br>
Nome della persona fisica<br>
Da valorizzare insieme all'elemento Cognome solo se non è valorizzato l'elemento Denominazione<br>
String, 1-60<br>
`anagraficaCessionario.setNome("Nome");`<br>
### Cognome<br>
Cognome della persona fisica<br>
Da valorizzare insieme all'elemento Nome solo se non è valorizzato l'elemento Denominazione<br>
String, 1-60<br>
`anagraficaCessionario.setCognome("Cognome");`<br>
### Titolo<br>
Titolo onorifico<br>
String, 2-10<br>
`anagraficaCessionario.setTitolo("Titolo");`<br>
### Codice EORI<br>
Numero del Codice EORI (Economic Operator Registration and Identification)
String, 13-17<br>
`anagraficaCessionario.setCodEORI("CodiceEORI");`<br>
### Chiusura Anagrafica<br>
`datiAnagraficiCessionario.setAnagrafica(anagraficaCessionario);`<br>

## Chiusura Dati Anagrafici<br>
`cessionarioCommittente.setDatiAnagrafici(datiAnagraficiCessionario);`<br>

* # Sede
(1,1) Dati della sede del cessionario / committente<br>
`IndirizzoType sedeCessionario = new IndirizzoType();`<br>
## Indirizzo<br>
Indirizzo della sede<br>
String, 1-60<br>
`sedeCessionario.setIndirizzo("Via a");`<br>
## Numero Civico<br>
Numero civico riferito all'indirizzo (non indicare se già presente nell'elemento indirizzo)<br>
String, 1-8<br>
`sedeCessionario.setNumeroCivico("12");`<br>
## CAP<br>
Codice Avviamento Postale<br>
String, 1-60<br>
`sedeCessionario.setCAP("12345");`<br>
## Comune<br>
Comune relativo alla sede<br>
String, 1-60<br>
`sedeCessionario.setComune("Comune");`<br>
## Provincia<br>
Sigla della provincia di appartenenza del comune, da valorizzare se l'elemento Nazione è uguale a IT<br>
String, 2<br>
`sedeCessionario.setProvincia("MI");`<br>
## Nazione<br>
Sigla della nazione espressa secondo lo [standard ISO 3166-1 alpha-2 code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) <br>
String, 2<br>
`sedeCessionario.setNazione("IT");`<br>
## Chiusura Sede:<br>
`cessionarioCommittente.setSede(sedeCessionario);`<br>

* # Stabile Organizzazione
(0,1) Da valorizzare se e solo se l'elemento FormatoTrasmissione è uguale a "FPR12" (fattura tra privati), nel caso di cessionario/committente non residente e con stabile organizzazione in Italia<br>
`IndirizzoType stabileOrganizzazione = new IndirizzoType();`<br>
## Indirizzo<br>
Indirizzo della stabile organizzazione in Italia<br>
String, 1-60<br>
`stabileOrganizzazione.setIndirizzo("Via a");`<br>
## Numero Civico<br>
Numero civico riferito all'indirizzo (non indicare se già presente nell'elemento indirizzo)<br>
String, 1-8<br>
`stabileOrganizzazione.setNumeroCivico("12");`<br>
## CAP<br>
Codice Avviamento Postale<br>
String, 1-60<br>
`stabileOrganizzazione.setCAP("12345");`<br>
## Comune<br>
Comune relativo alla stabile organizzazione in Italia<br>
String, 1-60<br>
`stabileOrganizzazione.setComune("Comune");`<br>
## Provincia<br>
Sigla della provincia di appartenenza del comune, da valorizzare se l'elemento Nazione è uguale a IT<br>
String, 2<br>
`stabileOrganizzazione.setProvincia("MI");`<br>
## Nazione<br>
Sigla della nazione espressa secondo lo [standard ISO 3166-1 alpha-2 code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) <br>
String, 2<br>
`stabileOrganizzazione.setNazione("IT");`<br>
## Chiusura Stabile Organizzazione:<br>
`cessionarioCommittente.setStabileOrganizzazione(stabileOrganizzazione);`<br>

* # Rappresentante Fiscale
(0,1) Da valorizzare se e solo se l'elemento FormatoTrasmissione è uguale a "FPR12" (fattura tra privati), che si avvale di rappresentante fiscale in Italia<br>
`RappresentanteFiscaleCessionarioType rappresentanteFiscaleCessionario = new RappresentanteFiscaleCessionarioType();`<br>

## Id Fiscale Rappresentante<br>
(1,1) Numero di identificazione fiscale ai fini IVA<br>
`IdFiscaleType idFiscaleRappresentante = new IdFiscaleType();`<br>
### ID Paese<br>
Sigla della nazione espressa secondo lo [standard ISO 3166-1 alpha-2 code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) <br>
String, 2<br>
`idFiscaleRappresentante.setIdPaese("IT");`<br>
### ID Codice<br>
Codice identificativo fiscale<br>
String, 1-28<br>
`idFiscaleRappresentante.setIdCodice("01234567890");`<br>
### Chiusura ID Fiscale Rappresentante:<br>
`rappresentanteFiscaleCessionario.setIdFiscaleIVA(idFiscaleRappresentante);`<br>

## Denominazione<br>
Ditta, denominazione o ragione sociale<br>
Da valorizzare solo se non sono valorizzati gli elementi Nome e Cognome<br>
String, 1-80
`rappresentanteFiscaleCessionario.setDenominazione("Denominazione");`<br>
## Nome<br>
Nome della persona fisica<br>
Da valorizzare insieme all'elemento Cognome solo se non è valorizzato l'elemento Denominazione<br>
String, 1-60<br>
`rappresentanteFiscaleCessionario.setNome("Nome");`<br>
## Cognome<br>
Cognome della persona fisica<br>
Da valorizzare insieme all'elemento Nome solo se non è valorizzato l'elemento Denominazione<br>
String, 1-60<br>
`rappresentanteFiscaleCessionario.setCognome("Cognome");`<br>
## Chiusura Rappresentante Fiscale<br>
`cessionarioCommittente.setRappresentanteFiscale(rappresentanteFiscaleCessionario);`