# Fattura Elettronica
Crea un nuovo oggetto Fattura Elettronica:<br>
`FatturaElettronicaType fatturaElettronica = new FatturaElettronicaType();`

## Formato Trasmissione:<br>
"Codice identificativo del tipo di trasmissione che si sta effettuando e del relativo formato"<br>
`fatturaElettronica.setVersione(FormatoTrasmissioneType.FPR_12);`<br><br>
Valori possibili:<br>
* FPA12 Formato di Trasmissione fattura verso PA
* FPR12 Formato di Trasmissione fattura verso privati

## Header:<br>
Blocco obbligatorio singolo (1,1)<br>
`FatturaElettronicaHeaderType fatturaElettronicaHeader = new FatturaElettronicaHeaderType();`<br>
...<br>
`fatturaElettronica.setFatturaElettronicaHeader(fatturaElettronicaHeader);`

## Body:<br>
Blocco obbligatorio (1,N)<br>
`FatturaElettronicaBodyType fatturaElettronicaBody = new FatturaElettronicaBodyType();`<br>
...<br>
`fatturaElettronica.getFatturaElettronicaBody().add(fatturaElettronicaBody);`