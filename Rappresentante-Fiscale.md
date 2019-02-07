* # Dati Anagrafici Rappresentante
Blocco singolo obbligatorio (1,1):<br>
`DatiAnagraficiRappresentanteType datiAnagraficiRappresentante = new DatiAnagraficiRappresentanteType();`<br>

## ID Fiscale Rappresentante:<br>
`IdFiscaleType idFiscaleRappresentante = new IdFiscaleType();`<br>

### ID Paese:<br>
Sigla della nazione espressa secondo lo [standard ISO 3166-1 alpha-2 code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2)
.<br>
`idFiscaleRappresentante.setIdCodice("IT");`<br>

### ID Codice:<br>
Codice identificativo fiscale:<br>
`idFiscaleRappresentante.setIdPaese("01234567890");`<br>

### Chiusura ID Fiscale Rappresentante:<br>
`datiAnagraficiRappresentante.setIdFiscaleIVA(idFiscaleRappresentante);`<br>

## Codice Fiscale:<br>
`datiAnagraficiRappresentante.setCodiceFiscale("01234567890");`<br>

## Anagrafica:<br>
`AnagraficaType anagraficaRappresentante = new AnagraficaType();`<br>

### Denominazione:<br>
`anagraficaRappresentante.setDenominazione("Nome Cedente Prestatore");`<br>

### Nome:<br>
`anagraficaRappresentante.setNome("Nome");`<br>

### Cognome:<br>
`anagraficaRappresentante.setCognome("Cognome");`<br>

### Titolo:<br>
`anagraficaRappresentante.setTitolo("Titolo");`<br>

### Codice EORI:<br>
`anagraficaRappresentante.setCodEORI("CodiceEORI");`<br>

### Chiusura Anagrafica:<br>
`datiAnagraficiRappresentante.setAnagrafica(anagraficaRappresentante);`<br>