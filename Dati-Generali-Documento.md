## Tipo Documento
`datiGeneraliDocumento.setTipoDocumento(TipoDocumentoType.TD_01);`
## Divisa
`datiGeneraliDocumento.setDivisa("EUR");`
## Data
`datiGeneraliDocumento.setData(FEUtils.dateToXmlGregCal(date));`
## Numero
`datiGeneraliDocumento.setNumero("1");`

## Dati Ritenuta
`DatiRitenutaType datiRitenuta = new DatiRitenutaType();`
### Tipo Ritenuta
`datiRitenuta.setTipoRitenuta(TipoRitenutaType.RT_01);`
### Importo Ritenuta
`datiRitenuta.setImportoRitenuta(new BigDecimal(0.00).setScale(2));`
### Aliquota Ritenuta
`datiRitenuta.setAliquotaRitenuta(new BigDecimal(0.00).setScale(2));`
### Causale Pagamento
`datiRitenuta.setCausalePagamento(CausalePagamentoType.A);`
### Chiusura Dati Ritenuta
`datiGeneraliDocumento.setDatiRitenuta(datiRitenuta);`

## Dati Bollo
`DatiBolloType datiBollo = new DatiBolloType();`
### Bollo Virtuale
`datiBollo.setBolloVirtuale(BolloVirtualeType.SI);`
### Importo Bollo
`datiBollo.setImportoBollo(new BigDecimal(0.00).setScale(2));`
### Chiusura Dati Bollo
`datiGeneraliDocumento.setDatiBollo(datiBollo);`

## Dati Cassa Previdenziale
`datiCassaPrevidenziale.setTipoCassa(TipoCassaType.TC_01);`
### Aliquota Cassa
`datiCassaPrevidenziale.setAlCassa(new BigDecimal(0.00).setScale(2));`
### Importo Contributo Cassa
`datiCassaPrevidenziale.setImportoContributoCassa(new BigDecimal(0.00).setScale(2));`
### Imponibile Cassa
`datiCassaPrevidenziale.setImponibileCassa(new BigDecimal(0.00).setScale(2));`
### Aliquota IVA
`datiCassaPrevidenziale.setAliquotaIVA(new BigDecimal(0.00).setScale(2));`
### Ritenuta
`datiCassaPrevidenziale.setRitenuta(RitenutaType.SI);`
### Natura
`datiCassaPrevidenziale.setNatura(NaturaType.N_1);`
### Riferimento Amministrazione
`datiCassaPrevidenziale.setRiferimentoAmministrazione("RiferimentoAmministrazione");`
### Chiusura Dati Cassa Previdenziale
`datiGeneraliDocumento.getDatiCassaPrevidenziale().add(datiCassaPrevidenziale);`

## Sconto Maggiorazione
`ScontoMaggiorazioneType scontoMaggiorazione = new ScontoMaggiorazioneType();`
### Tipo
`scontoMaggiorazione.setTipo(TipoScontoMaggiorazioneType.SC);`
### Percentuale
`scontoMaggiorazione.setPercentuale(new BigDecimal(0.00).setScale(2));`
### Importo
`scontoMaggiorazione.setImporto(new BigDecimal(0.00).setScale(2));`
### Chiusura Sconto Maggiorazione
`datiGeneraliDocumento.getScontoMaggiorazione().add(scontoMaggiorazione);`

## ImportoTotaleDocumento
`datiGeneraliDocumento.setImportoTotaleDocumento(new BigDecimal(100.00).setScale(2));`
## Arrotondamento
`datiGeneraliDocumento.setArrotondamento(new BigDecimal(0.00).setScale(2));`
## Causale
`datiGeneraliDocumento.getCausale().add("AAA");`
## Articolo 73
`datiGeneraliDocumento.setArt73(Art73Type.SI);`