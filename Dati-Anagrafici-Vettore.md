## Id Fiscale Vettore
(1,1) Numero di identificazione fiscale ai fini IVA<br>
`IdFiscaleType idFiscaleVettore = new IdFiscaleType();`
### Id Paese
Sigla della nazione espressa secondo lo [standard ISO 3166-1 alpha-2 code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) <br>
String, 2<br>
`idFiscaleCedente.setIdPaese("IT");`
### Id Codice
Codice identificativo fiscale<br>
String, 1-28<br>
`idFiscaleCedente.setIdCodice("01234567890");`
### Chiusura Id Vettore
`datiAnagraficiVettore.setIdFiscaleIVA(idFiscaleVettore);`
## Codice Fiscale
Numero di Codice Fiscale<br>
String, 11-16<br>
`datiAnagraficiVettore.setCodiceFiscale("01234567890");`
## Anagrafica
(1,1) Dati anagrafici identificativi del vettore<br>
`AnagraficaType anagraficaVettore = new AnagraficaType();`
### Denominazione
Ditta, denominazione o ragione sociale<br>
Da valorizzare solo se non sono valorizzati gli elementi Nome e Cognome<br>
String, 1-80<br>
`anagraficaVettore.setDenominazione("Denominazione Vettore");`
### Nome
Nome della persona fisica<br>
Da valorizzare insieme all'elemento Cognome solo se non è valorizzato l'elemento Denominazione<br>
String, 1-60<br>
`anagraficaVettore.setNome("Nome Vettore");`
### Cognome
Cognome della persona fisica<br>
Da valorizzare insieme all'elemento Nome solo se non è valorizzato l'elemento Denominazione<br>
String, 1-60<br>
`anagraficaVettore.setCognome("Cognome Vettore");`
### Titolo
Titolo onorifico<br>
String, 2-10<br>
`anagraficaVettore.setTitolo("Titolo Vettore");`
### Codice EORI
Numero del Codice EORI (Economic Operator Registration and Identification)<br>
String, 13-17<br>
`anagraficaVettore.setCodEORI("12534");`
### Chiusura Anagrafica
`datiAnagraficiVettore.setAnagrafica(anagraficaVettore);`
## Numero Licenza Guida
String, 1-20<br>
`datiAnagraficiVettore.setNumeroLicenzaGuida("1234");`