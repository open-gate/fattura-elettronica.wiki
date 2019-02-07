* # Dati Anagrafici Cedente
Blocco singolo obbligatorio (1,1):<br>
`DatiAnagraficiCedenteType datiAnagraficiCedente = new DatiAnagraficiCedenteType();`<br>

## ID Fiscale Cedente:<br>
`IdFiscaleType idFiscaleCedente = new IdFiscaleType();`<br>

### ID Paese:<br>
Sigla della nazione espressa secondo lo [standard ISO 3166-1 alpha-2 code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2)
.<br>
`idFiscaleCedente.setIdPaese("IT");`<br>

### ID Codice:<br>
Codice identificativo fiscale:<br>
`idFiscaleCedente.setIdCodice("01234567890");`<br>

### Chiusura ID Fiscale Cedente:<br>
`datiAnagraficiCedente.setIdFiscaleIVA(idFiscaleCedente);`<br>

## Codice Fiscale:<br>
`datiAnagraficiCedente.setCodiceFiscale("01234567890");`<br>

## Anagrafica:<br>
`AnagraficaType anagraficaCedente = new AnagraficaType();`<br>

### Denominazione:<br>
`anagraficaCedente.setDenominazione("Nome Cedente Prestatore");`<br>

### Nome:<br>
`anagraficaCedente.setNome("Nome");`<br>

### Cognome:<br>
`anagraficaCedente.setCognome("Cognome");`<br>

### Titolo:<br>
`anagraficaCedente.setTitolo("Titolo");`<br>

### Codice EORI:<br>
`anagraficaCedente.setCodEORI("CodiceEORI");`<br>

### Chiusura Anagrafica:<br>
`datiAnagraficiCedente.setAnagrafica(anagraficaCedente);`<br>

## Albo Professionale:<br>
`datiAnagraficiCedente.setAlboProfessionale("Albo Professionale");`<br>

## Provincia Albo:<br>
`datiAnagraficiCedente.setProvinciaAlbo("Provincia Albo");`<br>

## Numero Iscrizione Albo:<br>
`datiAnagraficiCedente.setNumeroIscrizioneAlbo("Numero Iscrizione Albo");`<br>

## Data Iscrizione Albo:<br>
`datiAnagraficiCedente.setDataIscrizioneAlbo(FEUtils.dateToXmlGregCal(date));`<br>

## Regime Fiscale:<br>
`datiAnagraficiCedente.setRegimeFiscale(RegimeFiscaleType.RF_01);`<br>

## Chiusura Dati Anagrafici:<br>
`cedentePrestatore.setDatiAnagrafici(datiAnagraficiCedente);`<br>

* # Sede
`IndirizzoType sedeCedente = new IndirizzoType();`<br>

## Indirizzo:<br>
`sedeCedente.setIndirizzo("Via a");`<br>

## Numero Civico:<br>
`sedeCedente.setNumeroCivico("12");`<br>

## CAP:<br>
`sedeCedente.setCAP("12345");`<br>

## Comune:<br>
`sedeCedente.setComune("Comune");`<br>

## Provincia:<br>
`sedeCedente.setProvincia("MI");`<br>

## Nazione:<br>
`sedeCedente.setNazione("IT");`<br>

## Chiusura Sede:<br>
`cedentePrestatore.setSede(sedeCedente);`<br>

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
`cedentePrestatore.setStabileOrganizzazione(stabileOrganizzazione);`<br>

* # Iscrizione REA
`IscrizioneREAType iscrizioneREA = new IscrizioneREAType();`<br>

## Ufficio:<br>
`iscrizioneREA.setUfficio("MI");`<br>

## Numero REA:<br>
`iscrizioneREA.setNumeroREA("1234567");`<br>

## Capitale Sociale:<br>
`iscrizioneREA.setCapitaleSociale(new BigDecimal(10000.00).setScale(2));`<br>

## Socio Unico:<br>
`iscrizioneREA.setSocioUnico(SocioUnicoType.SU);`<br>

## Stato Liquidazione:<br>
`iscrizioneREA.setStatoLiquidazione(StatoLiquidazioneType.LN);`<br>

## Chiusura Iscrizione REA:<br>
`cedentePrestatore.setIscrizioneREA(iscrizioneREA);`<br>

* # Contatti
`ContattiType contattiCedente = new ContattiType();`<br>

## Telefono:<br>
`contattiCedente.setTelefono("1112223344");`<br>

## Fax:<br>
`contattiCedente.setFax("2224446688");`<br>

## Email:<br>
`contattiCedente.setEmail("mail@mail.it");`<br>

## Chiusura Contatti:<br>
`cedentePrestatore.setContatti(contattiCedente);`<br>

# Riferimento Amministrazione
`cedentePrestatore.setRiferimentoAmministrazione("Rif");`<br>