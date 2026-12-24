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

- 24 dicembre 2026: predisposta la prima procedura Android manuale. Non sono state lanciate compilazioni automatiche o pubblicati APK.

## Per chi prepara una compilazione
Il modello Android in `.github/workflows/android-on-demand.yml` parte solo su richiesta dell'account proprietario, da un ramo `build/` con un progetto Gradle compatibile in `workspace/project`. Prima di caricare qualsiasi file è obbligatorio controllare localmente che i contenuti siano pubblicabili; il filtro dei nomi in CI è solo una protezione aggiuntiva, non prova l'assenza di dati privati. Il modello produce un candidato non firmato, controlla il pacchetto e la versione, non pubblica release e non usa chiavi private. Gli artefatti temporanei hanno durata di un giorno. Il primo collaudo effettivo avverrà con un progetto richiesto e autorizzato; altri tipi di programmi richiederanno un modello appropriato.
