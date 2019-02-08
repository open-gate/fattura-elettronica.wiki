* ## Dati Trasmissione
(1,1) Informazioni che identificano univocamente il soggetto che trasmette, il documento trasmesso, il formato in cui è stato trasmesso il documento e il soggetto destinatario<br>
`DatiTrasmissioneType datiTrasmissione = new DatiTrasmissioneType();`<br>
Vedi [Dati Trasmissione](https://github.com/open-gate/fattura-elettronica/wiki/Dati-Trasmissione)<br>
`fatturaElettronicaHeader.setDatiTrasmissione(datiTrasmissione);` <br>

* ## Cedente Prestatore
(1,1) Dati relativi al cedente / prestatore (fornitore)<br>
`CedentePrestatoreType cedentePrestatore = new CedentePrestatoreType();`<br>
Vedi [Cedente Prestatore](https://github.com/open-gate/fattura-elettronica/wiki/Cedente-Prestatore)<br>
`fatturaElettronicaHeader.setCedentePrestatore(cedentePrestatore);`<br>

* ## Rappresentante Fiscale
(0,1) Da valorizzare nei casi in cui il cedente / prestatore si avvalga di un rappresentante fiscale in Italia<br>
`RappresentanteFiscaleType rappresentanteFiscale = new RappresentanteFiscaleType();`<br>
Vedi [Rappresentante Fiscale](https://github.com/open-gate/fattura-elettronica/wiki/Rappresentante-Fiscale)<br>
`fatturaElettronicaHeader.setRappresentanteFiscale(rappresentanteFiscale);`<br>

* ## Cessionario Committente
(1,1) Dati relativi al cessionario / committente (cliente)<br>
`CessionarioCommittenteType cessionarioCommittente = new CessionarioCommittenteType();`<br>
Vedi [Cessionario Committente](https://github.com/open-gate/fattura-elettronica/wiki/Cedente-Prestatore)<br>
`fatturaElettronicaHeader.setCessionarioCommittente(cessionarioCommittente);`<br>

* ## Terzo Intermediario O Soggetto Emittente
(0,1) Dati relativi al soggetto terzo che emette fattura per conto del cedente / prestatore<br>
`TerzoIntermediarioSoggettoEmittenteType terzoIntermediarioSoggettoEmittente = new TerzoIntermediarioSoggettoEmittenteType();`<br>
Vedi [Terzo Intermediario O Soggetto Emittente](https://github.com/open-gate/fattura-elettronica/wiki/Terzo-Intermediario-O-Soggetto-Emittente)<br>
`fatturaElettronicaHeader.setTerzoIntermediarioOSoggettoEmittente(terzoIntermediarioSoggettoEmittente);`<br>

## Soggetto Emittente:<br>
Indica se la fattura è emessa dal cessionario/committente oppure da un terzo per conto del cedente/prestatore
* SoggettoEmittenteType.CC - Cessionario/committente
* SoggettoEmittenteType.TZ - Soggetto terzo

`fatturaElettronicaHeader.setSoggettoEmittente(SoggettoEmittenteType.CC);`