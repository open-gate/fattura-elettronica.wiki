## Nome Attachment
Nome dell'allegato<br>
String, 1-60<br>
`allegato.setNomeAttachment(file.getFileName());`<br>

## Algoritmo Compressione
Algoritmo usato per comprimere l'attachment<br>
String, 1-10<br>
`allegato.setAlgoritmoCompressione("ZIP");`<br>

## Formato Attachment
Formato dell'attachment<br>
String, 1-10<br>
`allegato.setFormatoAttachment("PDF");`<br>

## Descrizione Attachment
Descrizione del documento<br>
String, 1-100<br>
`allegato.setDescrizioneAttachment("Descrizione");`<br>

## Attachment
Contiene il documento allegato alla fattura<br>
`allegato.setAttachment(Files.readAllBytes(file.toPath()));`<br>