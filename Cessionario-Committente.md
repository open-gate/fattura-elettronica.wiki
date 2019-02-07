* # Dati Anagrafici Cessionario
Blocco singolo obbligatorio (1,1):<br>
`DatiAnagraficiCessionarioType datiAnagraficiCessionario = new DatiAnagraficiCessionarioType();`<br>

## ID Fiscale Cessionario:<br>
`IdFiscaleType idFiscaleCessionario = new IdFiscaleType();`<br>

### ID Paese:<br>
Sigla della nazione espressa secondo lo [standard ISO 3166-1 alpha-2 code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2)
.<br>
`idFiscaleCessionario.setIdPaese("IT");`<br>

### ID Codice:<br>
Codice identificativo fiscale:<br>
`idFiscaleCessionario.setIdCodice("01234567890");`<br>

### Chiusura ID Fiscale Cessionario:<br>
`datiAnagraficiCessionario.setIdFiscaleIVA(idFiscaleCessionario);`<br>

## Codice Fiscale:<br>
`datiAnagraficiCessionario.setCodiceFiscale("01234567890");`<br>

## Anagrafica:<br>
`AnagraficaType anagraficaCessionario = new AnagraficaType();`<br>

### Denominazione:<br>
`anagraficaCessionario.setDenominazione("Nome Cessionario Committente");`<br>

### Nome:<br>
`anagraficaCessionario.setNome("Nome");`<br>

### Cognome:<br>
`anagraficaCessionario.setCognome("Cognome");`<br>

### Titolo:<br>
`anagraficaCessionario.setTitolo("Titolo");`<br>

### Codice EORI:<br>
`anagraficaCessionario.setCodEORI("CodiceEORI");`<br>

### Chiusura Anagrafica:<br>
`datiAnagraficiCessionario.setAnagrafica(anagraficaCessionario);`<br>

## Chiusura Dati Anagrafici:<br>
`cessionarioCommittente.setDatiAnagrafici(datiAnagraficiCessionario);`<br>

* # Sede
`IndirizzoType sedeCessionario = new IndirizzoType();`<br>

## Indirizzo:<br>
`sedeCessionario.setIndirizzo("Via a");`<br>

## Numero Civico:<br>
`sedeCessionario.setNumeroCivico("12");`<br>

## CAP:<br>
`sedeCessionario.setCAP("12345");`<br>

## Comune:<br>
`sedeCessionario.setComune("Comune");`<br>

## Provincia:<br>
`sedeCessionario.setProvincia("MI");`<br>

## Nazione:<br>
`sedeCessionario.setNazione("IT");`<br>

## Chiusura Sede:<br>
`cessionarioCommittente.setSede(sedeCessionario);`<br>

* # Stabile Organizzazione
`IndirizzoType stabileOrganizzazione = new IndirizzoType();`<br>

## Indirizzo:<br>
`stabileOrganizzazione.setIndirizzo("Via a");`<br>

## Numero Civico:<br>
`stabileOrganizzazione.setNumeroCivico("12");`<br>

## CAP:<br>
`stabileOrganizzazione.setCAP("12345");`<br>

## Comune:<br>
`stabileOrganizzazione.setComune("Comune");`<br>

## Provincia:<br>
`stabileOrganizzazione.setProvincia("MI");`<br>

## Nazione:<br>
`stabileOrganizzazione.setNazione("IT");`<br>

## Chiusura Stabile Organizzazione:<br>
`cessionarioCommittente.setStabileOrganizzazione(stabileOrganizzazione);`<br>

* # Rappresentante Fiscale
`RappresentanteFiscaleCessionarioType rappresentanteFiscaleCessionario = new RappresentanteFiscaleCessionarioType();`<br>

## Id Fiscale Rappresentante:<br>
`IdFiscaleType idFiscaleRappresentante = new IdFiscaleType();`<br>

### ID Paese:<br>
Sigla della nazione espressa secondo lo [standard ISO 3166-1 alpha-2 code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2)
.<br>
`idFiscaleRappresentante.setIdPaese("IT");`<br>

### ID Codice:<br>
Codice identificativo fiscale:<br>
`idFiscaleRappresentante.setIdCodice("01234567890");`<br>

### Chiusura ID Fiscale Rappresentante:<br>
`rappresentanteFiscaleCessionario.setIdFiscaleIVA(idFiscaleRappresentante);`<br>

## Denominazione:<br>
`rappresentanteFiscaleCessionario.setDenominazione("Denominazione");`<br>

## Nome:<br>
`rappresentanteFiscaleCessionario.setNome("Nome");`<br>

## Cognome:<br>
`rappresentanteFiscaleCessionario.setCognome("Cognome");`<br>

## Chiusura Rappresentante Fiscale:<br>
`cessionarioCommittente.setRappresentanteFiscale(rappresentanteFiscaleCessionario);`