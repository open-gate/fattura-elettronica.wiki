* ## Dati Generali Documento
`DatiGeneraliDocumentoType datiGeneraliDocumento = new DatiGeneraliDocumentoType();`<br>
Vedi [Dati Generali Documento](https://github.com/open-gate/fattura-elettronica/wiki/Dati-Generali-Documento) <br>
`fatturaElettronicaBody.setDatiGenerali(datiGenerali);`<br>

* ## Dati Ordine Acquisto
Blocco contenente le informazioni relative all'ordine di acquisto<br>
`DatiDocumentiCorrelatiType datiOrdineAcquisto = new DatiDocumentiCorrelatiType();`
### Riferimento Numero Linea
Linea di dettaglio della fattura a cui si fa riferimento (se il riferimento è all'intera fattura, non viene valorizzato)<br>
`datiOrdineAcquisto.getRiferimentoNumeroLinea().add(1);`
### ID Documento
Numero del documento<br>
`datiOrdineAcquisto.setIdDocumento("1");`
### Data
Data del documento<br>
`datiOrdineAcquisto.setData(FEUtils.dateToXmlGregCal(date));`
### Numero Item
Identificativo della singola voce all'interno del documento<br>
`datiOrdineAcquisto.setNumItem("7");`
### Codice Commessa Convenzione
Codice della commessa o della convenzione<br>
`datiOrdineAcquisto.setCodiceCommessaConvenzione("123");`
### Codice CUP
Rappresenta il codice gestito dal CIPE che caratterizza ogni progetto di investimento pubblico (Codice Unitario Progetto)
`datiOrdineAcquisto.setCodiceCUP("1234");`
### Codice CIG
Rappresenta il Codice Identificativo della Gara<br>
`datiOrdineAcquisto.setCodiceCIG("15267");`
### Chiusura Dati Ordine Acquisto
`datiGenerali.getDatiOrdineAcquisto().add(datiOrdineAcquisto);`

* ## Dati Contratto
* ## Dati Convenzione
* ## Dati Ricezione
* ## Dati Fatture Collegate

* ## Dati SAL
Blocco da valorizzare nei casi di fattura per stato di avanzamento<br>
`DatiSALType datiSAL = new DatiSALType();`
### Riferimento Fase
Fase dello stato di avanzamento cui il documento si riferisce<br>
`datiSAL.setRiferimentoFase(3);`
### Dati SAL
`datiGenerali.getDatiSAL().add(datiSAL);`

* ## Dati DDT
Blocco da valorizzare nei casi di fattura "differita" per indicare il documento con cui è stato consegnato il bene<br>
`DatiDDTType datiDDT = new DatiDDTType();`
### Numero DDT
Numero del documento di trasporto<br>
`datiDDT.setNumeroDDT("2");`
### Data DDT
Data del documento di trasporto<br>
`datiDDT.setDataDDT(FEUtils.dateToXmlGregCal(date));`
### Riferimento Numero Linea
Linea di dettaglio della fattura cui si riferisce il DDT<br>
`datiDDT.getRiferimentoNumeroLinea().add(4);`

* ## Dati Trasporto
`DatiTrasportoType datiTrasporto = new DatiTrasportoType();`<br>
Vedi [Dati Trasporto](https://github.com/open-gate/fattura-elettronica/wiki/Dati-Trasporto) <br>
`datiGenerali.setDatiTrasporto(datiTrasporto);`<br>

* ## Fattura Principale
`FatturaPrincipaleType fatturaPrincipale = new FatturaPrincipaleType();`
### Numero Fattura Principale
`fatturaPrincipale.setNumeroFatturaPrincipale("1");`
### Data Fattura Principale
`fatturaPrincipale.setDataFatturaPrincipale(FEUtils.dateToXmlGregCal(date));`
### Chiusura Fattura Principale
`datiGenerali.setFatturaPrincipale(fatturaPrincipale);`