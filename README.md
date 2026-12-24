# Build-Hub

## A cosa serve
È il banco di lavoro temporaneo per compilare programmi e applicazioni quando richiesti. Non è un archivio di progetti o di download.

## Come funziona
1. Si prepara un insieme minimo di sorgenti autorizzati alla pubblicazione.
2. Si controlla che non contenga dati personali, credenziali, chiavi, rapporti, file privati o materiali di terzi non autorizzati.
3. GitHub Actions compila il candidato senza firma privata e senza accedere a depositi riservati.
4. Il file viene verificato e, quando necessario, firmato separatamente in ambiente privato. La versione pronta viene pubblicata nel deposito dei download.
5. Si rimuovono i file temporanei e gli artefatti superflui soltanto dopo aver verificato il risultato. Il repository resta disponibile per il lavoro successivo.

**Importante:** questo repository è pubblico. Cancellare un file in seguito non garantisce che non ne esistano copie o tracce nella storia Git. Vi entrano soltanto contenuti che possono essere pubblici. Non comprende alcuna chiave di firma né accesso a repository privati.

## Diario
- 24 dicembre 2026: creato il deposito pubblico, inizialmente con la sola documentazione. La procedura di compilazione e verifica verrà configurata e collaudata su richiesta.
