## Dati Generali Documento
(1,1) Dati generali della fattura
`DatiGeneraliDocumentoType datiGeneraliDocumento = new DatiGeneraliDocumentoType();`<br>
Vedi [Dati Generali Documento](https://github.com/open-gate/fattura-elettronica/wiki/Dati-Generali-Documento) <br>
`fatturaElettronicaBody.setDatiGenerali(datiGenerali);`<br>

## Dati Ordine Acquisto
(0,N) Blocco contenente le informazioni relative all'ordine di acquisto<br>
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
Rappresenta il codice gestito dal CIPE che caratterizza ogni progetto di investimento pubblico (Codice Unitario Progetto)<br>
`datiOrdineAcquisto.setCodiceCUP("1234");`
### Codice CIG
Rappresenta il Codice Identificativo della Gara<br>
`datiOrdineAcquisto.setCodiceCIG("15267");`
### Chiusura Dati Ordine Acquisto
`datiGenerali.getDatiOrdineAcquisto().add(datiOrdineAcquisto);`

## Dati Contratto
(0,N) Informazioni relative al contratto<br>
`DatiDocumentiCorrelatiType datiContratto = new DatiDocumentiCorrelatiType();`
### Riferimento Numero Linea
Linea di dettaglio della fattura a cui si fa riferimento (se il riferimento è all'intera fattura, non viene valorizzato)<br>
`datiContratto.getRiferimentoNumeroLinea().add(1);`
### ID Documento
Numero del documento<br>
`datiContratto.setIdDocumento("1");`
### Data
Data del documento<br>
`datiContratto.setData(FEUtils.dateToXmlGregCal(date));`
### Numero Item
Identificativo della singola voce all'interno del documento<br>
`datiContratto.setNumItem("7");`
### Codice Commessa Convenzione
Codice della commessa o della convenzione<br>
`datiContratto.setCodiceCommessaConvenzione("123");`
### Codice CUP
Rappresenta il codice gestito dal CIPE che caratterizza ogni progetto di investimento pubblico (Codice Unitario Progetto)<br>
`datiContratto.setCodiceCUP("1234");`
### Codice CIG
Rappresenta il Codice Identificativo della Gara<br>
`datiContratto.setCodiceCIG("15267");`
### Chiusura Dati Contratto
`datiGenerali.getDatiContratto().add(datiContratto);`

## Dati Convenzione
(0,N) informazioni relative alla convenzione<br>
`DatiDocumentiCorrelatiType datiConvenzione = new DatiDocumentiCorrelatiType();`
### Riferimento Numero Linea
Linea di dettaglio della fattura a cui si fa riferimento (se il riferimento è all'intera fattura, non viene valorizzato)<br>
`datiConvenzione.getRiferimentoNumeroLinea().add(1);`
### ID Documento
Numero del documento<br>
`datiConvenzione.setIdDocumento("1");`
### Data
Data del documento<br>
`datiConvenzione.setData(FEUtils.dateToXmlGregCal(date));`
### Numero Item
Identificativo della singola voce all'interno del documento<br>
`datiConvenzione.setNumItem("7");`
### Codice Commessa Convenzione
Codice della commessa o della convenzione<br>
`datiConvenzione.setCodiceCommessaConvenzione("123");`
### Codice CUP
Rappresenta il codice gestito dal CIPE che caratterizza ogni progetto di investimento pubblico (Codice Unitario Progetto)<br>
`datiConvenzione.setCodiceCUP("1234");`
### Codice CIG
Rappresenta il Codice Identificativo della Gara<br>
`datiConvenzione.setCodiceCIG("15267");`
### Chiusura Dati Convenzione
`datiGenerali.getDatiConvenzione().add(datiConvenzione);`

## Dati Ricezione
(0,N) Informazioni relative ai dati presenti sul sistema gestionale in uso presso la PA (Agenzie Fiscali) riguardanti la fase di ricezione<br>
`DatiDocumentiCorrelatiType datiRicezione = new DatiDocumentiCorrelatiType();`
### Riferimento Numero Linea
Linea di dettaglio della fattura a cui si fa riferimento (se il riferimento è all'intera fattura, non viene valorizzato)<br>
`datiRicezione.getRiferimentoNumeroLinea().add(1);`
### ID Documento
Numero del documento<br>
`datiRicezione.setIdDocumento("1");`
### Data
Data del documento<br>
`datiRicezione.setData(FEUtils.dateToXmlGregCal(date));`
### Numero Item
Identificativo della singola voce all'interno del documento<br>
`datiRicezione.setNumItem("7");`
### Codice Commessa Convenzione
Codice della commessa o della convenzione<br>
`datiRicezione.setCodiceCommessaConvenzione("123");`
### Codice CUP
Rappresenta il codice gestito dal CIPE che caratterizza ogni progetto di investimento pubblico (Codice Unitario Progetto)<br>
`datiRicezione.setCodiceCUP("1234");`
### Codice CIG
Rappresenta il Codice Identificativo della Gara<br>
`datiRicezione.setCodiceCIG("15267");`
### Chiusura Dati Ricezione
`datiGenerali.getDatiRicezione().add(datiRicezione);`

## Dati Fatture Collegate
(0,N) Blocco contenente le informazioni relative alle fatture precedentemente trasmesse e alle quali si collega il documento presente, riguarda i casi di invio di nota di credito e/o di fatture di conguaglio a fronte di precedenti fatture di acconto<br>
`DatiDocumentiCorrelatiType datiFattureCollegate = new DatiDocumentiCorrelatiType();`
### Riferimento Numero Linea
Linea di dettaglio della fattura a cui si fa riferimento (se il riferimento è all'intera fattura, non viene valorizzato)<br>
`datiFattureCollegate.getRiferimentoNumeroLinea().add(1);`
### ID Documento
Numero del documento<br>
`datiFattureCollegate.setIdDocumento("1");`
### Data
Data del documento<br>
`datiFattureCollegate.setData(FEUtils.dateToXmlGregCal(date));`
### Numero Item
Identificativo della singola voce all'interno del documento<br>
`datiFattureCollegate.setNumItem("7");`
### Codice Commessa Convenzione
Codice della commessa o della convenzione<br>
`datiFattureCollegate.setCodiceCommessaConvenzione("123");`
### Codice CUP
Rappresenta il codice gestito dal CIPE che caratterizza ogni progetto di investimento pubblico (Codice Unitario Progetto)<br>
`datiFattureCollegate.setCodiceCUP("1234");`
### Codice CIG
Rappresenta il Codice Identificativo della Gara<br>
`datiFattureCollegate.setCodiceCIG("15267");`
### Chiusura Dati Fatture Collegate
`datiGenerali.getDatiFattureCollegate().add(datiFattureCollegate);

## Dati SAL
Blocco da valorizzare nei casi di fattura per stato di avanzamento<br>
`DatiSALType datiSAL = new DatiSALType();`
### Riferimento Fase
Fase dello stato di avanzamento cui il documento si riferisce<br>
`datiSAL.setRiferimentoFase(3);`
### Dati SAL
`datiGenerali.getDatiSAL().add(datiSAL);`

## Dati DDT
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

## Dati Trasporto
`DatiTrasportoType datiTrasporto = new DatiTrasportoType();`<br>
Vedi [Dati Trasporto](https://github.com/open-gate/fattura-elettronica/wiki/Dati-Trasporto) <br>
`datiGenerali.setDatiTrasporto(datiTrasporto);`<br>

## Fattura Principale
`FatturaPrincipaleType fatturaPrincipale = new FatturaPrincipaleType();`
### Numero Fattura Principale
`fatturaPrincipale.setNumeroFatturaPrincipale("1");`
### Data Fattura Principale
`fatturaPrincipale.setDataFatturaPrincipale(FEUtils.dateToXmlGregCal(date));`
### Chiusura Fattura Principale
`datiGenerali.setFatturaPrincipale(fatturaPrincipale);`