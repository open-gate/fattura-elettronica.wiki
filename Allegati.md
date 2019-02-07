## Nome Attachment
Nome dell'allegato<br>
`allegato.setNomeAttachment(file.getFileName());`<br>

## Algoritmo Compressione
Algoritmo usato per comprimere l'attachment<br>
`allegato.setAlgoritmoCompressione("ZIP");`<br>

## Formato Attachment
Formato dell'attachment<br>
`allegato.setFormatoAttachment("PDF");`<br>

## Descrizione Attachment
Descrizione del documento<br>
`allegato.setDescrizioneAttachment("Descrizione");`<br>

## Attachment
Contiene il documento allegato alla fattura<br>
`allegato.setAttachment(Files.readAllBytes(file.toPath()););`<br>