* ## ID Trasmittente
Blocco singolo obbligatorio (1,1):<br>
`IdFiscaleType idTrasmittente = new IdFiscaleType();`<br><br>
### ID Paese:<br>
Sigla della nazione espressa secondo lo [standard ISO 3166-1 alpha-2 code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2)
.<br>
`idTrasmittente.setIdPaese("IT");`<br><br>

### ID Codice:<br>
Codice identificativo fiscale:<br>
`idTrasmittente.setIdCodice("01234567890");`<br><br>

### Chiusura ID Trasmittente:<br>
`datiTrasmissione.setIdTrasmittente(idTrasmittente);`<br>

* ## Progressivo Invio<br>
Formato alfanumerico, lunghezza massima di 10 caratteri.<br>
Numerazione attribuita dal soggetto che trasmette, secondo sue proprie regole.<br>
`datiTrasmissione.setProgressivoInvio("000");`

* ## Formato Trasmissione<br>
"Codice identificativo del tipo di trasmissione che si sta effettuando e del relativo formato"<br>
Valori possibili:<br>
* FPA12 Formato di Trasmissione fattura verso PA
* FPR12 Formato di Trasmissione fattura verso privati

`datiTrasmissione.setFormatoTrasmissione(FormatoTrasmissioneType.FPR_12);`

* ## Codice Destinatario<br>
--Per le fatture verso la PA: <br>
"contiene il codice, di 6 caratteri, dell'ufficio destinatario della fattura, definito dall'amministrazione di appartenenza come riportato nella rubrica “Indice PA”. "<br>
--Per le fatture verso privati: <br>
"contiene il codice, di 7 caratteri, assegnato dal Sdi ai soggetti che hanno accreditato un canale;
qualora il destinatario non abbia accreditato un canale presso Sdi e riceva via PEC le fatture, l'elemento deve essere valorizzato con tutti zeri ('0000000')."<br>
`datiTrasmissione.setCodiceDestinatario("0000000");`<br>
* ## Contatti Trasmittente<br>
`ContattiTrasmittenteType contattiTrasmittente = new ContattiTrasmittenteType();`

### Telefono:<br>
`contattiTrasmittente.setTelefono("0001112233");`<br>

### Mail:<br>
`contattiTrasmittente.setEmail("mail@mail.it");`<br>

### Chiusura Contatti Trasmittente:<br>
`datiTrasmissione.setContattiTrasmittente(contattiTrasmittente);`

* ## PEC Destinatario
Indirizzo PEC al quale inviare il documento se il destinatario riceve via PEC le fatture:<br>
`datiTrasmissione.setPECDestinatario("mail@pec.it");`