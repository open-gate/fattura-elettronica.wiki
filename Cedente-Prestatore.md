* # Dati Anagrafici Cedente
(1,1) Dati fiscali, anagrafici e professionali del cedente / prestatore<br>
`DatiAnagraficiCedenteType datiAnagraficiCedente = new DatiAnagraficiCedenteType();`<br>

## ID Fiscale Cedente:<br>
(1,1) Numero di identificazione fiscale ai fini IVA<br>
`IdFiscaleType idFiscaleCedente = new IdFiscaleType();`<br>

### ID Paese:<br>
Sigla della nazione espressa secondo lo [standard ISO 3166-1 alpha-2 code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2)
.<br>
String, 2<br>
`idFiscaleCedente.setIdPaese("IT");`<br>

### ID Codice:<br>
Codice identificativo fiscale:<br>
String, 1-28<br>
`idFiscaleCedente.setIdCodice("01234567890");`<br>

### Chiusura ID Fiscale Cedente:<br>
`datiAnagraficiCedente.setIdFiscaleIVA(idFiscaleCedente);`<br>

## Codice Fiscale:<br>
Numero di Codice Fiscale<br>
String, 11-16<br>
`datiAnagraficiCedente.setCodiceFiscale("01234567890");`<br>

## Anagrafica:<br>
(1,1) Dati anagrafici identificativi del cedente / prestatore<br>
`AnagraficaType anagraficaCedente = new AnagraficaType();`<br>

### Denominazione:<br>
Ditta, denominazione o ragione sociale<br>
Da valorizzare solo se non sono valorizzati gli elementi Nome e Cognome<br>
String, 1-80
`anagraficaCedente.setDenominazione("Nome Cedente Prestatore");`<br>

### Nome:<br>
Nome della persona fisica<br>
Da valorizzare insieme all'elemento Cognome solo se non è valorizzato l'elemento Denominazione<br>
String, 1-60<br>
`anagraficaCedente.setNome("Nome");`<br>

### Cognome:<br>
Cognome della persona fisica<br>
Da valorizzare insieme all'elemento Nome solo se non è valorizzato l'elemento Denominazione<br>
String, 1-60<br>
`anagraficaCedente.setCognome("Cognome");`<br>

### Titolo:<br>
Titolo onorifico<br>
String, 2-10<br>
`anagraficaCedente.setTitolo("Titolo");`<br>

### Codice EORI:<br>
Numero del Codice EORI (Economic Operator Registration and Identification)
String, 13-17<br>
`anagraficaCedente.setCodEORI("CodiceEORI");`<br>

### Chiusura Anagrafica:<br>
`datiAnagraficiCedente.setAnagrafica(anagraficaCedente);`<br>

## Albo Professionale:<br>
Nome dell'albo professionale<br>
String, 1-60<br>
`datiAnagraficiCedente.setAlboProfessionale("Albo Professionale");`<br>

## Provincia Albo:<br>
Sigla della provincia di competenza dell'albo professionale<br>
String, 2<br>
`datiAnagraficiCedente.setProvinciaAlbo("Provincia Albo");`<br>

## Numero Iscrizione Albo:<br>
Numero di iscrizione all'albo professionale<br>
String, 1-60
`datiAnagraficiCedente.setNumeroIscrizioneAlbo("Numero Iscrizione Albo");`<br>

## Data Iscrizione Albo:<br>
Data di iscrizione all'albo professionale<br>
[Formato Date](https://github.com/open-gate/fattura-elettronica/wiki/Date) <br>
`datiAnagraficiCedente.setDataIscrizioneAlbo(FEUtils.dateToXmlGregCal(date));`<br>

## Regime Fiscale:<br>
Regime fiscale<br>
* RegimeFiscaleType.RF_01 - Ordinario
* RegimeFiscaleType.RF_02 - Contribuenti minimi (art. 1, c.96-117, L. 244/2007);
* RegimeFiscaleType.RF_04 - Agricoltura e attività connesse e pesca (artt. 34 e 34-bis, D.P.R. 633/1972)
* RegimeFiscaleType.RF_05 - Vendita sali e tabacchi (art. 74, c.1, D.P.R. 633/1972)
* RegimeFiscaleType.RF_06 - Commercio dei fiammiferi (art. 74, c.1, D.P.R. 633/1972)
* RegimeFiscaleType.RF_07 - Editoria (art. 74, c.1, D.P.R. 633/1972)
* RegimeFiscaleType.RF_08 - Gestione di servizi di telefonia pubblica (art. 74, c.1, D.P.R. 633/1972)
* RegimeFiscaleType.RF_09 - Rivendita di documenti di trasporto pubblico e di sosta (art. 74, c.1, D.P.R. 633/1972)
* RegimeFiscaleType.RF_10 - Intrattenimenti, giochi e altre attività di cui alla tariffa allegata al D.P.R. n. 640/72 (art. 74, c.6, D.P.R. 633/1972)
* RegimeFiscaleType.RF_11 - Agenzie di viaggi e turismo (art. 74-ter, D.P.R. 633/1972)
* RegimeFiscaleType.RF_12 - Agriturismo (art. 5, c.2, L. 413/1991)
* RegimeFiscaleType.RF_13 - Vendite a domicilio (art. 25-bis, c.6, D.P.R. 600/1973)
* RegimeFiscaleType.RF_14 - Rivendita di beni usati, di oggetti d’arte, d’antiquariato o da collezione (art. 36, D.L. 41/1995)
* RegimeFiscaleType.RF_15 - Agenzie di vendite all’asta di oggetti d’arte, antiquariato o da collezione (art. 40-bis, D.L. 41/1995)
* RegimeFiscaleType.RF_16 - IVA per cassa P.A. (art. 6, c.5, D.P.R. 633/1972)
* RegimeFiscaleType.RF_17 - IVA per cassa (art. 32-bis, D.L. 83/2012)
* RegimeFiscaleType.RF_18 - Altro
* RegimeFiscaleType.RF_19 - Forfettario (art.1, c. 54-89, L. 190/2014)
<br>
`datiAnagraficiCedente.setRegimeFiscale(RegimeFiscaleType.RF_01);`<br>

## Chiusura Dati Anagrafici:<br>
`cedentePrestatore.setDatiAnagrafici(datiAnagraficiCedente);`<br>

* # Sede
(1,1) Dati della sede del cedente / prestatore<br>
`IndirizzoType sedeCedente = new IndirizzoType();`<br>
## Indirizzo:<br>
Indirizzo della sede del cedente o prestatore<br>
String, 1-60<br>
`sedeCedente.setIndirizzo("Via a");`<br>
## Numero Civico:<br>
Numero civico riferito all'indirizzo (non indicare se già presente nell'elemento indirizzo)
String, 1-8<br>
`sedeCedente.setNumeroCivico("12");`<br>
## CAP:<br>
Codice Avviamento Postale<br>
String, 1-60
`sedeCedente.setCAP("12345");`<br>
## Comune:<br>
Comune relativo alla sede del cedente / prestatore<br>
String, 1-60<br>
`sedeCedente.setComune("Comune");`<br>
## Provincia:<br>
Sigla della provincia di appartenenza del comune, da valorizzare se l'elemento Nazione è uguale a IT<br>
String, 2<br>
`sedeCedente.setProvincia("MI");`<br>
## Nazione:<br>
Sigla della nazione espressa secondo lo [standard ISO 3166-1 alpha-2 code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) <br>
String, 2<br>
`sedeCedente.setNazione("IT");`<br>
## Chiusura Sede:<br>
`cedentePrestatore.setSede(sedeCedente);`<br>

* # Stabile Organizzazione
(0,1) Da valorizzare nei casi di cedente / prestatore non residente, con stabile organizzazione in Italia<br>
`IndirizzoType stabileOrganizzazione = new IndirizzoType();`<br>
## Indirizzo:<br>
Indirizzo della stabile organizzazione in Italia<br>
String, 1-60<br>
`stabileOrganizzazione.setIndirizzo("Via a");`<br>
## Numero Civico:<br>
Numero civico riferito all'indirizzo (non indicare se già presente nell'elemento indirizzo)
String, 1-8<br>
`stabileOrganizzazione.setNumeroCivico("12");`<br>
## CAP:<br>
Codice Avviamento Postale<br>
String, 1-60
`stabileOrganizzazione.setCAP("12345");`<br>
## Comune:<br>
Comune relativo alla stabile organizzazione in Italia<br>
String, 1-60<br>
`stabileOrganizzazione.setComune("Comune");`<br>
## Provincia:<br>
Sigla della provincia di appartenenza del comune, da valorizzare se l'elemento Nazione è uguale a IT<br>
String, 2<br>
`stabileOrganizzazione.setProvincia("MI");`<br>
## Nazione:<br>
Sigla della nazione espressa secondo lo [standard ISO 3166-1 alpha-2 code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) <br>
String, 2<br>
`stabileOrganizzazione.setNazione("IT");`<br>
## Chiusura Stabile Organizzazione:<br>
`cedentePrestatore.setStabileOrganizzazione(stabileOrganizzazione);`<br>

* # Iscrizione REA
(0,1) Da valorizzare nei casi di società iscritte nel registro delle imprese<br>
String, 2<br>
`IscrizioneREAType iscrizioneREA = new IscrizioneREAType();`<br>
## Ufficio:<br>
Sigla della provincia dell'Ufficio del registro delle imprese presso il quale è registrata la società<br>
String, 2<br>
`iscrizioneREA.setUfficio("MI");`<br>
## Numero REA:<br>
Numero di iscrizione al registro delle imprese<br>
String, 1-20<br>
`iscrizioneREA.setNumeroREA("1234567");`<br>
## Capitale Sociale:<br>
Nei casi di società di capitali (SpA, SApA, SRL), l'elemento va valorizzato per indicare il capitale sociale<br>
BigDecimal, 4-15<br>
`iscrizioneREA.setCapitaleSociale(new BigDecimal(10000.00).setScale(2));`<br>
## Socio Unico:<br>
Nei casi di società per azioni e a responsabilità limitata, l'elemento va valorizzato per indicare se vi è un socio unico oppure se vi sono più soci<br>
* SocioUnicoType.SU - La società è a socio unico.
* SocioUnicoType.SM - La società NON è a socio unico
<br>
`iscrizioneREA.setSocioUnico(SocioUnicoType.SU);`<br>
## Stato Liquidazione:<br>
Indica se la Società si trova in stato di liquidazione<br>
* StatoLiquidazioneType.LN - La società è in stato di liquidazione
* StatoLiquidazioneType.LS - La società NON è in stato di liquidazione
<br>
`iscrizioneREA.setStatoLiquidazione(StatoLiquidazioneType.LN);`<br>
## Chiusura Iscrizione REA:<br>
`cedentePrestatore.setIscrizioneREA(iscrizioneREA);`<br>

* # Contatti
(0,1) Dati relativi ai contatti del cedente / prestatore<br>
`ContattiType contattiCedente = new ContattiType();`<br>
## Telefono:<br>
Contatto telefonico fisso o mobile<br>
String, 5-12<br>
`contattiCedente.setTelefono("1112223344");`<br>
## Fax:<br>
Numero di fax<br>
String, 5-12<br>
`contattiCedente.setFax("2224446688");`<br>
## Email:<br>
Indirizzo di posta elettronica<br>
String, 7-256<br>
`contattiCedente.setEmail("mail@mail.it");`<br>
## Chiusura Contatti:<br>
`cedentePrestatore.setContatti(contattiCedente);`<br>

# Riferimento Amministrazione
Codice identificativo del cedente / prestatore ai fini amministrativo-contabili<br>
String, 1-20<br>
`cedentePrestatore.setRiferimentoAmministrazione("Rif");`<br>