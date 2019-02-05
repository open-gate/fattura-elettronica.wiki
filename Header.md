## Dati Trasmissione
`DatiTrasmissioneType datiTrasmissione = new DatiTrasmissioneType();`

* ### ID Trasmittente
Blocco singolo obbligatorio (1,1):<br>
`IdFiscaleType idTrasmittente = new IdFiscaleType();`<br><br>
ID Paese:<br>
Sigla della nazione espressa secondo lo [standard ISO 3166-1 alpha-2 code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2)
.<br>
`idTrasmittente.setIdPaese("IT");`<br><br>
ID Codice:<br>
Codice identificativo fiscale:<br>
`idTrasmittente.setIdCodice("01234567890");`<br><br>
Chiusura ID Trasmittente:<br>
`datiTrasmissione.setIdTrasmittente(idTrasmittente);`<br>
* ### Progressivo Invio<br>
Formato alfanumerico, lunghezza massima di 10 caratteri.<br>
Numerazione attribuita dal soggetto che trasmette, secondo sue proprie regole.<br>
`datiTrasmissione.setProgressivoInvio("000");`