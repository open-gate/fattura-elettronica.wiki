* ## Dati Generali
(1,1) Dati generali della fattura e di eventuali documenti correlati<br>
`DatiGeneraliType datiGenerali = new DatiGeneraliType();`<br>
Vedi [Dati Generali](https://github.com/open-gate/fattura-elettronica/wiki/Dati-Generali)<br>
`fatturaElettronicaBody.setDatiGenerali(datiGenerali);` <br>

* ## Dati Beni Servizi
(1,1) Elementi necessari a determinare il valore dei beni e/o dei servizi formanti oggetto dell'operazione<br>
`DatiBeniServiziType datiBeniServizi = new DatiBeniServiziType();`<br>
Vedi [Dati Beni Servizi](https://github.com/open-gate/fattura-elettronica/wiki/Dati-Beni-Servizi)<br>
`fatturaElettronicaBody.setDatiBeniServizi(datiBeniServizi);` <br>

* ## Dati Veicoli
(0,1) Dati relativi ai veicoli<br>
`DatiVeicoliType datiVeicoli = new DatiVeicoliType();`<br>
Vedi [Dati Veicoli](https://github.com/open-gate/fattura-elettronica/wiki/Dati-Veicoli)<br>
`fatturaElettronicaBody.setDatiVeicoli(datiVeicoli);` <br>

* ## Dati Pagamento
(0,N) Modalità di pagamento per la cessione/prestazione rappresentata in fattura<br>
`DatiPagamentoType datiPagamento = new DatiPagamentoType();`<br>
Vedi [Dati Pagamento](https://github.com/open-gate/fattura-elettronica/wiki/Dati-Pagamento)<br>
`fatturaElettronicaBody.getDatiPagamento().add(datiPagamento);` <br>

* ## Allegati
(0,N) Dati relativi ad eventuali allegati<br>
`AllegatiType allegati = new AllegatiType();`<br>
Vedi [Allegati](https://github.com/open-gate/fattura-elettronica/wiki/Allegati)<br>
`fatturaElettronicaBody.getAllegati().add(allegati);` <br>
