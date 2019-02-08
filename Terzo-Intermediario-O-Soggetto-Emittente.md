* # Dati Anagrafici Terzo Intermediario O Soggetto Emittente
(1,1) Dati fiscali e anagrafici del terzo intermediario<br>
`DatiAnagraficiTerzoIntermediarioType datiAnagraficiTerzoIntermediario = new DatiAnagraficiTerzoIntermediarioType();`<br>

## ID Fiscale Terzo Intermediario:<br>
(1,1) Numero di identificazione fiscale ai fini IVA<br>
`IdFiscaleType idFiscaleTerzoIntermediario = new IdFiscaleType();`<br>

### ID Paese:<br>
Sigla della nazione espressa secondo lo standard ISO 3166-1 alpha-2 code<br>
String, 2<br>
`idFiscaleTerzoIntermediario.setIdCodice("IT");`<br>

### ID Codice:<br>
Codice identificativo fiscale<br>
String, 1-28<br>
`idFiscaleTerzoIntermediario.setIdPaese("01234567890");`<br>

### Chiusura ID Fiscale Terzo Intermediario:<br>
`datiAnagraficiTerzoIntermediario.setIdFiscaleIVA(idFiscaleTerzoIntermediario);`<br>

## Codice Fiscale:<br>
Numero di Codice Fiscale<br>
String, 11-16<br>
`datiAnagraficiTerzoIntermediario.setCodiceFiscale("01234567890");`<br>

## Anagrafica:<br>
(1,1) Dati anagrafici identificativi del terzo intermediario<br>
`AnagraficaType anagraficaTerzoIntermediario = new AnagraficaType();`<br>

### Denominazione:<br>
Ditta, denominazione o ragione sociale<br>
Da valorizzare solo se non sono valorizzati gli elementi Nome e Cognome<br>
String, 1-80<br>
`anagraficaTerzoIntermediario.setDenominazione("Nome Cedente Prestatore");`<br>

### Nome:<br>
Nome della persona fisica<br>
Da valorizzare insieme all'elemento Cognome solo se non è valorizzato l'elemento Denominazione<br>
String, 1-60<br>
`anagraficaTerzoIntermediario.setNome("Nome");`<br>

### Cognome:<br>
Cognome della persona fisica<br>
Da valorizzare insieme all'elemento Nome solo se non è valorizzato l'elemento Denominazione<br>
String, 1-60<br>
`anagraficaTerzoIntermediario.setCognome("Cognome");`<br>

### Titolo:<br>
Titolo onorifico<br>
String, 2-10<br>
`anagraficaTerzoIntermediario.setTitolo("Titolo");`<br>

### Codice EORI:<br>
Numero del Codice EORI (Economic Operator Registration and Identification)<br>
String, 13-17<br>
`anagraficaTerzoIntermediario.setCodEORI("CodiceEORI");`<br>

### Chiusura Anagrafica:<br>
`datiAnagraficiTerzoIntermediario.setAnagrafica(anagraficaTerzoIntermediario);`<br>