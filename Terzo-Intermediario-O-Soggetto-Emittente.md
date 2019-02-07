* # Dati Anagrafici Terzo Intermediario O Soggetto Emittente
Blocco singolo obbligatorio (1,1):<br>
`DatiAnagraficiTerzoIntermediarioType datiAnagraficiTerzoIntermediario = new DatiAnagraficiTerzoIntermediarioType();`<br>

## ID Fiscale Terzo Intermediario:<br>
`IdFiscaleType idFiscaleTerzoIntermediario = new IdFiscaleType();`<br>

### ID Paese:<br>
Sigla della nazione espressa secondo lo [standard ISO 3166-1 alpha-2 code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2)
.<br>
`idFiscaleTerzoIntermediario.setIdCodice("IT");`<br>

### ID Codice:<br>
Codice identificativo fiscale:<br>
`idFiscaleTerzoIntermediario.setIdPaese("01234567890");`<br>

### Chiusura ID Fiscale Terzo Intermediario:<br>
`datiAnagraficiTerzoIntermediario.setIdFiscaleIVA(idFiscaleTerzoIntermediario);`<br>

## Codice Fiscale:<br>
`datiAnagraficiTerzoIntermediario.setCodiceFiscale("01234567890");`<br>

## Anagrafica:<br>
`AnagraficaType anagraficaTerzoIntermediario = new AnagraficaType();`<br>

### Denominazione:<br>
`anagraficaTerzoIntermediario.setDenominazione("Nome Cedente Prestatore");`<br>

### Nome:<br>
`anagraficaTerzoIntermediario.setNome("Nome");`<br>

### Cognome:<br>
`anagraficaTerzoIntermediario.setCognome("Cognome");`<br>

### Titolo:<br>
`anagraficaTerzoIntermediario.setTitolo("Titolo");`<br>

### Codice EORI:<br>
`anagraficaTerzoIntermediario.setCodEORI("CodiceEORI");`<br>

### Chiusura Anagrafica:<br>
`datiAnagraficiTerzoIntermediario.setAnagrafica(anagraficaTerzoIntermediario);`<br>