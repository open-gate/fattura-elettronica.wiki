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
Integer, 4<br>
`datiOrdineAcquisto.getRiferimentoNumeroLinea().add(1);`
### ID Documento
Numero del documento<br>
String, 1-20<br>
`datiOrdineAcquisto.setIdDocumento("1");`
### Data
Data del documento<br>
[Formato Date](https://github.com/open-gate/fattura-elettronica/wiki/Date) <br>
`datiOrdineAcquisto.setData(FEUtils.dateToXmlGregCal(date));`
### Numero Item
Identificativo della singola voce all'interno del documento<br>
String, 1-20<br>
`datiOrdineAcquisto.setNumItem("7");`
### Codice Commessa Convenzione
Codice della commessa o della convenzione<br>
String, 1-100<br>
`datiOrdineAcquisto.setCodiceCommessaConvenzione("123");`
### Codice CUP
Rappresenta il codice gestito dal CIPE che caratterizza ogni progetto di investimento pubblico (Codice Unitario Progetto)<br>
String, 1-15<br>
`datiOrdineAcquisto.setCodiceCUP("1234");`
### Codice CIG
Rappresenta il Codice Identificativo della Gara<br>
String, 1-15<br>
`datiOrdineAcquisto.setCodiceCIG("15267");`
### Chiusura Dati Ordine Acquisto
`datiGenerali.getDatiOrdineAcquisto().add(datiOrdineAcquisto);`

## Dati Contratto
(0,N) Informazioni relative al contratto<br>
`DatiDocumentiCorrelatiType datiContratto = new DatiDocumentiCorrelatiType();`
### Riferimento Numero Linea
Linea di dettaglio della fattura a cui si fa riferimento (se il riferimento è all'intera fattura, non viene valorizzato)<br>
Integer, 4<br>
`datiContratto.getRiferimentoNumeroLinea().add(1);`
### ID Documento
Numero del documento<br>
String, 1-20<br>
`datiContratto.setIdDocumento("1");`
### Data
Data del documento<br>
[Formato Date](https://github.com/open-gate/fattura-elettronica/wiki/Date) <br>
`datiContratto.setData(FEUtils.dateToXmlGregCal(date));`
### Numero Item
Identificativo della singola voce all'interno del documento<br>
String, 1-20<br>
`datiContratto.setNumItem("7");`
### Codice Commessa Convenzione
Codice della commessa o della convenzione<br>
String, 1-100<br>
`datiContratto.setCodiceCommessaConvenzione("123");`
### Codice CUP
Rappresenta il codice gestito dal CIPE che caratterizza ogni progetto di investimento pubblico (Codice Unitario Progetto)<br>
String, 1-15<br>
`datiContratto.setCodiceCUP("1234");`
### Codice CIG
Rappresenta il Codice Identificativo della Gara<br>
String, 1-15<br>
`datiContratto.setCodiceCIG("15267");`
### Chiusura Dati Contratto
`datiGenerali.getDatiContratto().add(datiContratto);`

## Dati Convenzione
(0,N) informazioni relative alla convenzione<br>
`DatiDocumentiCorrelatiType datiConvenzione = new DatiDocumentiCorrelatiType();`
### Riferimento Numero Linea
Linea di dettaglio della fattura a cui si fa riferimento (se il riferimento è all'intera fattura, non viene valorizzato)<br>
Integer, 4<br>
`datiConvenzione.getRiferimentoNumeroLinea().add(1);`
### ID Documento
Numero del documento<br>
String, 1-20<br>
`datiConvenzione.setIdDocumento("1");`
### Data
Data del documento<br>
[Formato Date](https://github.com/open-gate/fattura-elettronica/wiki/Date) <br>
`datiConvenzione.setData(FEUtils.dateToXmlGregCal(date));`
### Numero Item
Identificativo della singola voce all'interno del documento<br>
String, 1-20<br>
`datiConvenzione.setNumItem("7");`
### Codice Commessa Convenzione
Codice della commessa o della convenzione<br>
String, 1-100<br>
`datiConvenzione.setCodiceCommessaConvenzione("123");`
### Codice CUP
Rappresenta il codice gestito dal CIPE che caratterizza ogni progetto di investimento pubblico (Codice Unitario Progetto)<br>
String, 1-15<br>
`datiConvenzione.setCodiceCUP("1234");`
### Codice CIG
Rappresenta il Codice Identificativo della Gara<br>
String, 1-15<br>
`datiConvenzione.setCodiceCIG("15267");`
### Chiusura Dati Convenzione
`datiGenerali.getDatiConvenzione().add(datiConvenzione);`

## Dati Ricezione
(0,N) Informazioni relative ai dati presenti sul sistema gestionale in uso presso la PA (Agenzie Fiscali) riguardanti la fase di ricezione<br>
`DatiDocumentiCorrelatiType datiRicezione = new DatiDocumentiCorrelatiType();`
### Riferimento Numero Linea
Linea di dettaglio della fattura a cui si fa riferimento (se il riferimento è all'intera fattura, non viene valorizzato)<br>
Integer, 4<br>
`datiRicezione.getRiferimentoNumeroLinea().add(1);`
### ID Documento
Numero del documento<br>
String, 1-20<br>
`datiRicezione.setIdDocumento("1");`
### Data
Data del documento<br>
[Formato Date](https://github.com/open-gate/fattura-elettronica/wiki/Date) <br>
`datiRicezione.setData(FEUtils.dateToXmlGregCal(date));`
### Numero Item
Identificativo della singola voce all'interno del documento<br>
String, 1-20<br>
`datiRicezione.setNumItem("7");`
### Codice Commessa Convenzione
Codice della commessa o della convenzione<br>
String, 1-100<br>
`datiRicezione.setCodiceCommessaConvenzione("123");`
### Codice CUP
Rappresenta il codice gestito dal CIPE che caratterizza ogni progetto di investimento pubblico (Codice Unitario Progetto)<br>
String, 1-15<br>
`datiRicezione.setCodiceCUP("1234");`
### Codice CIG
Rappresenta il Codice Identificativo della Gara<br>
String, 1-15<br>
`datiRicezione.setCodiceCIG("15267");`
### Chiusura Dati Ricezione
`datiGenerali.getDatiRicezione().add(datiRicezione);`

## Dati Fatture Collegate
(0,N) Blocco contenente le informazioni relative alle fatture precedentemente trasmesse e alle quali si collega il documento presente, riguarda i casi di invio di nota di credito e/o di fatture di conguaglio a fronte di precedenti fatture di acconto<br>
`DatiDocumentiCorrelatiType datiFattureCollegate = new DatiDocumentiCorrelatiType();`
### Riferimento Numero Linea
Linea di dettaglio della fattura a cui si fa riferimento (se il riferimento è all'intera fattura, non viene valorizzato)<br>
Integer, 4<br>
`datiFattureCollegate.getRiferimentoNumeroLinea().add(1);`
### ID Documento
Numero del documento<br>
String, 1-20<br>
`datiFattureCollegate.setIdDocumento("1");`
### Data
Data del documento<br>
[Formato Date](https://github.com/open-gate/fattura-elettronica/wiki/Date) <br>
`datiFattureCollegate.setData(FEUtils.dateToXmlGregCal(date));`
### Numero Item
Identificativo della singola voce all'interno del documento<br>
String, 1-20<br>
`datiFattureCollegate.setNumItem("7");`
### Codice Commessa Convenzione
Codice della commessa o della convenzione<br>
String, 1-100<br>
`datiFattureCollegate.setCodiceCommessaConvenzione("123");`
### Codice CUP
Rappresenta il codice gestito dal CIPE che caratterizza ogni progetto di investimento pubblico (Codice Unitario Progetto)<br>
String, 1-15<br>
`datiFattureCollegate.setCodiceCUP("1234");`
### Codice CIG
Rappresenta il Codice Identificativo della Gara<br>
String, 1-15<br>
`datiFattureCollegate.setCodiceCIG("15267");`
### Chiusura Dati Fatture Collegate
`datiGenerali.getDatiFattureCollegate().add(datiFattureCollegate);

## Dati SAL
(0,N) Da valorizzare nei casi di fattura per stato di avanzamento<br>
`DatiSALType datiSAL = new DatiSALType();`
### Riferimento Fase
Fase dello stato di avanzamento cui il documento si riferisce<br>
Integer, 1-3<br>
`datiSAL.setRiferimentoFase(3);`
### Dati SAL
`datiGenerali.getDatiSAL().add(datiSAL);`

## Dati DDT
(0,N) Da valorizzare nei casi di fattura "differita" per indicare il documento con cui è stato consegnato il bene<br>
`DatiDDTType datiDDT = new DatiDDTType();`
### Numero DDT
Numero del documento di trasporto<br>
String, 1-20<br>
`datiDDT.setNumeroDDT("2");`
### Data DDT
Data del documento di trasporto<br>
[Formato Date](https://github.com/open-gate/fattura-elettronica/wiki/Date) <br>
`datiDDT.setDataDDT(FEUtils.dateToXmlGregCal(date));`
### Riferimento Numero Linea
Linea di dettaglio della fattura cui si riferisce il DDT<br>
Integer, 4<br>
`datiDDT.getRiferimentoNumeroLinea().add(4);`

## Dati Trasporto
(0,1) Nei casi di fattura "accompagnatoria" per inserire informazioni relative al trasporto<br>
`DatiTrasportoType datiTrasporto = new DatiTrasportoType();`<br>
Vedi [Dati Trasporto](https://github.com/open-gate/fattura-elettronica/wiki/Dati-Trasporto) <br>
`datiGenerali.setDatiTrasporto(datiTrasporto);`<br>

## Fattura Principale
(0,1) Da valorizzare nei casi di fatture per operazioni accessorie, emesse dagli 'autotrasportatori' per usufruire delle agevolazioni in materia di registrazione e pagamento dell' IVA<br>
`FatturaPrincipaleType fatturaPrincipale = new FatturaPrincipaleType();`
### Numero Fattura Principale
Numero della fattura relativa al trasporto di beni, da indicare sulle fatture emesse dagli autotrasportatori per certificare le operazioni accessorie<br>
String, 1-20<br>
`fatturaPrincipale.setNumeroFatturaPrincipale("1");`
### Data Fattura Principale
Data della fattura di cui all'elemento Numero Fattura Principale<br>
[Formato Date](https://github.com/open-gate/fattura-elettronica/wiki/Date) <br>
`fatturaPrincipale.setDataFatturaPrincipale(FEUtils.dateToXmlGregCal(date));`
### Chiusura Fattura Principale
`datiGenerali.setFatturaPrincipale(fatturaPrincipale);`