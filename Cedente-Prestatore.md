* ### Dati Anagrafici Cedente
Blocco singolo obbligatorio (1,1):<br>
`DatiAnagraficiCedenteType datiAnagraficiCedente = new DatiAnagraficiCedenteType();`<br><br>
ID Fiscale Cedente:<br>
`IdFiscaleType idFiscaleCedente = new IdFiscaleType();`<br><br>
ID Paese:<br>
Sigla della nazione espressa secondo lo [standard ISO 3166-1 alpha-2 code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2)
.<br>
`idFiscaleCedente.setIdPaese("IT");`<br><br>
ID Codice:<br>
Codice identificativo fiscale:<br>
`idFiscaleCedente.setIdCodice("01234567890");`<br><br>
Chiusura ID Fiscale Cedente:<br>
`datiAnagraficiCedente.setIdFiscaleIVA(idFiscaleCedente);`<br><br>
Codice Fiscale:<br>
`datiAnagraficiCedente.setCodiceFiscale("01234567890");`<br><br>
Anagrafica:<br>
`AnagraficaType anagraficaCedente = new AnagraficaType();`<br><br>
Denominazione:<br>
`anagraficaCedente.setDenominazione("Nome Cedente Prestatore");`<br><br>
Nome:<br>
Cognome:<br>
Titolo:<br>
Codice EORI:<br>
Chiusura Anagrafica:<br>
Albo Professionale:<br>
Provincia Albo:<br>
Numero Iscrizione Albo:<br>
Data Iscrizione Albo:<br>
Regime Fiscale:<br>
Chiusura Dati Anagrafici:<br>
* ### Sede
Indirizzo:<br>
Numero Civico:<br>
CAP:<br>
Comune:<br>
Provincia:<br>
Nazione:<br>
Chiusura Sede:<br>