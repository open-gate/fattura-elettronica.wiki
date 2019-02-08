* # Dati Anagrafici Rappresentante
(1,1) Dati fiscali e anagrafici del rappresentante fiscale del cedente / prestatore<br>
`DatiAnagraficiRappresentanteType datiAnagraficiRappresentante = new DatiAnagraficiRappresentanteType();`<br>

## ID Fiscale Rappresentante<br>
(1,1) Numero di identificazione fiscale ai fini IVA<br>
`IdFiscaleType idFiscaleRappresentante = new IdFiscaleType();`<br>
### ID Paese<br>
Sigla della nazione espressa secondo lo [standard ISO 3166-1 alpha-2 code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) <br>
String, 2<br>
`idFiscaleRappresentante.setIdCodice("IT");`<br>
### ID Codice<br>
Codice identificativo fiscale<br>
String, 1-28<br>
`idFiscaleRappresentante.setIdPaese("01234567890");`<br>
### Chiusura ID Fiscale Rappresentante<br>
`datiAnagraficiRappresentante.setIdFiscaleIVA(idFiscaleRappresentante);`<br>

## Codice Fiscale<br>
Numero di Codice Fiscale<br>
String, 11-16<br>
`datiAnagraficiRappresentante.setCodiceFiscale("01234567890");`<br>

## Anagrafica<br>
(1,1) Dati anagrafici identificativi del rappresentante fiscale del cedente / prestatore<br>
`AnagraficaType anagraficaRappresentante = new AnagraficaType();`<br>
### Denominazione:<br>
Ditta, denominazione o ragione sociale<br>
Da valorizzare solo se non sono valorizzati gli elementi Nome e Cognome<br>
String, 1-80<br>
`anagraficaRappresentante.setDenominazione("Nome Cedente Prestatore");`<br>
### Nome:<br>
Nome della persona fisica<br>
Da valorizzare insieme all'elemento Cognome solo se non è valorizzato l'elemento Denominazione<br>
String, 1-60<br>
`anagraficaRappresentante.setNome("Nome");`<br>
### Cognome:<br>
Cognome della persona fisica<br>
Da valorizzare insieme all'elemento Nome solo se non è valorizzato l'elemento Denominazione<br>
String, 1-60<br>
`anagraficaRappresentante.setCognome("Cognome");`<br>
### Titolo:<br>
Titolo onorifico<br>
String, 2-10<br>
`anagraficaRappresentante.setTitolo("Titolo");`<br>
### Codice EORI:<br>
Numero del Codice EORI (Economic Operator Registration and Identification)<br>
String, 13-17<br>
`anagraficaRappresentante.setCodEORI("CodiceEORI");`<br>
### Chiusura Anagrafica:<br>
`datiAnagraficiRappresentante.setAnagrafica(anagraficaRappresentante);`<br>