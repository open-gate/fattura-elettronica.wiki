* ## ID Trasmittente
(1,1) Identificativo univoco del soggetto trasmittente<br>
`IdFiscaleType idTrasmittente = new IdFiscaleType();`<br>
### ID Paese:<br>
Sigla della nazione espressa secondo lo [standard ISO 3166-1 alpha-2 code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) <br>
String, 2<br>
`idTrasmittente.setIdPaese("IT");`<br>

### ID Codice:<br>
Codice identificativo fiscale<br>
String, 1-28<br>
`idTrasmittente.setIdCodice("01234567890");`<br>

### Chiusura ID Trasmittente:<br>
`datiTrasmissione.setIdTrasmittente(idTrasmittente);`<br>

* ## Progressivo Invio<br>
Numerazione attribuita dal soggetto che trasmette, secondo sue proprie regole.<br>
String, 1-10<br>
`datiTrasmissione.setProgressivoInvio("000");`<br>

* ## Formato Trasmissione<br>
Codice identificativo del tipo di trasmissione che si sta effettuando e del relativo formato<br>
Valori possibili:<br>
* FormatoTrasmissioneType.FPA_12 Formato di Trasmissione fattura verso PA
* FormatoTrasmissioneType.FPR_12 Formato di Trasmissione fattura verso privati

`datiTrasmissione.setFormatoTrasmissione(FormatoTrasmissioneType.FPR_12);`

* ## Codice Destinatario<br>
Fatture verso la PA: <br>
Codice, di 6 caratteri, dell'ufficio destinatario della fattura, definito dall'amministrazione di appartenenza come riportato nella rubrica “Indice PA”.<br>
Fatture verso privati: <br>
Codice, di 7 caratteri, assegnato dal Sdi ai soggetti che hanno accreditato un canale, qualora il destinatario non abbia accreditato un canale presso Sdi e riceva via PEC le fatture, l'elemento deve essere valorizzato con tutti zeri ("0000000").<br>
String, 6-7<br>
`datiTrasmissione.setCodiceDestinatario("0000000");`<br>

* ## Contatti Trasmittente<br>
(0,1) Dati relativi ai contatti del trasmittente<br>
`ContattiTrasmittenteType contattiTrasmittente = new ContattiTrasmittenteType();`<br>
### Telefono:<br>
Contatto telefonico fisso o mobile
String, 5-12<br>
`contattiTrasmittente.setTelefono("0001112233");`<br>
### Mail:<br>
Indirizzo di posta elettronica
String, 7-256<br>
`contattiTrasmittente.setEmail("mail@mail.it");`<br>
### Chiusura Contatti Trasmittente:<br>
`datiTrasmissione.setContattiTrasmittente(contattiTrasmittente);`

* ## PEC Destinatario
Indirizzo PEC al quale inviare il documento se il destinatario riceve via PEC le fatture:<br>
String, 7-256<br>
`datiTrasmissione.setPECDestinatario("mail@pec.it");`