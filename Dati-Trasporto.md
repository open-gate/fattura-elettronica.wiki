## Dati Anagrafici Vettore
Blocco contenente i dati fiscali e anagrafici del vettore<br>
`DatiAnagraficiVettoreType datiAnagraficiVettore = new DatiAnagraficiVettoreType();`<br>
Vedi [Dati Anagrafici Vettore](https://github.com/open-gate/fattura-elettronica/wiki/Dati-Anagrafici-Vettore) <br>
`datiTrasporto.setDatiAnagraficiVettore(datiAnagraficiVettore);`

## Mezzo di Trasporto
Mezzo utilizzato per il trasporto<br>
String, 1-80<br>
## Causale Trasporto
Causale del trasporto<br>
String, 1-100<br>
## Numero Colli
Numero dei colli trasportati<br>
Integer, 1-4<br>
## Descrizione
Descrizione relativa ai colli trasportati<br>
String, 1-100<br>
## Unità di Misura Peso
Unità di misura riferita al peso della merce<br>
String, 1-10<br>
## Peso Lordo
Peso lordo della merce<br>
BigDecimal, 4-7<br>
## Peso Netto
Peso netto della merce<br>
BigDecimal, 4-7<br>
## Data Ora Ritiro
Data e ora del ritiro della merce<br>
[Formato Date](https://github.com/open-gate/fattura-elettronica/wiki/Date) <br>
## Data Inizio Trasporto
Data di inizio del trasporto<br>
[Formato Date](https://github.com/open-gate/fattura-elettronica/wiki/Date) <br>
## Tipo Resa
Codifica del termine di resa espresso secondo lo standard ICC-Camera di Commercio Internazionale (Incoterms)<br>
* a
* b
## Indirizzo Resa
(0,1) Dati dell'indirizzo di resa<br>
### Indirizzo
Indirizzo di resa<br>
String, 1-60<br>
### Numero Civico
Numero civico riferito all'indirizzo di resa (non indicare se già presente nell'elemento informativo Indirizzo)<br>
String, 1-8<br>
### CAP
Codice Avviamento Postale<br>
String, 5<br>
### Comune
Comune ove ha sede l'indirizzo di resa<br>
String, 1-60<br>
### Provincia
Sigla della provincia di appartenenza del comune<br>
String, 2<br>
### Nazione
Sigla della nazione espressa secondo lo [standard ISO 3166-1 alpha-2 code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) <br>
String, 2<br>
## Data Ora Consegna
Data e ora della consegna della merce<br>
[Formato Date](https://github.com/open-gate/fattura-elettronica/wiki/Date) <br>
