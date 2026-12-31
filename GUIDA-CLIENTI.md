# Shield 1.0.5 per Windows

## Windows su Snapdragon e ARM64

Su Windows 11 ARM64 scegli **Shield-Setup-1.2.0-arm64.exe**. Il programma, WebView2Loader e il motore ClamAV sono ARM64 nativi. Sono necessari .NET Framework 4.8.1 e Microsoft Edge WebView2 Runtime. Su Intel e AMD usa il pacchetto x64. I due pacchetti mantengono le stesse funzioni, lingue e preferenze personali.

Per passare dalla versione x64 già installata su un PC Snapdragon, attendi il termine delle scansioni, scegli **Esci** dall'icona accanto all'orologio e avvia il nuovo setup ARM64. Il setup aggiorna la cartella di installazione e conserva le preferenze e le firme. Il motore ARM64 viene scaricato all'attivazione, in una cartella separata dal motore precedente.

Shield di Uscorp Tech permette di verificare un download, avviare scansioni e controllare lo stato della protezione del PC. È gratuito e funziona senza account.

**Tieni attivo Microsoft Defender o l’antivirus che già protegge il PC.** Shield mostra il provider riconosciuto da Windows e gli lascia la protezione in tempo reale e la quarantena.

## Aggiornamento dalla 1.0.3 o 1.0.4

Per questa volta [scarica Shield dal sito Uscorp Tech](https://www.uscorp.it/download/shield/). Il pulsante di aggiornamento di queste versioni può fermarsi prima dell’avvio del programma di installazione. Attendi la fine delle scansioni, fai clic destro sull’icona accanto all’orologio e scegli **Esci**. Apri il file scaricato con un doppio clic e premi **Aggiorna**. Non disinstallare la versione precedente.

## Installazione

1. Usa il file `Shield-Setup-1.0.5.exe` per Windows 10 o 11 x64. Se hai già aperto Shield, attendi la fine delle scansioni e scegli **Esci** dal menu dell’icona accanto all’orologio. Se hai ancora la versione 1.0.2, chiudila con la X.
2. Il setup è privo di firma Authenticode. Windows potrebbe segnalare un autore sconosciuto. Se Windows blocca il file o hai dubbi sull’origine, **interrompi l’installazione** e [contatta Uscorp Tech](https://www.uscorp.it/contatti/).
3. Apri il file. Lascia selezionate le prime due opzioni per creare il collegamento **Uscorp Shield** sul desktop e avviare Shield nell’area di notifica a ogni accesso. Puoi scegliere separatamente se aprire la finestra subito dopo l’installazione e se controllare gli aggiornamenti anche dopo l’uscita.
4. Premi **Installa** o **Aggiorna**. Windows richiede la conferma di un amministratore per installare Shield in `Programmi\Uscorp Tech\Shield`. Se manca Microsoft Edge WebView2, il programma ti indirizza alla pagina Microsoft. Troverai Shield anche nel menu Start.
5. Consulta **Panoramica** e **Sicurezza** per vedere lo stato di antivirus, firewall e Defender. I comandi di Defender possono risultare indisponibili quando è attivo un altro antivirus o il PC è gestito da un’organizzazione.

## L’icona accanto all’orologio

Al successivo accesso a Windows, Shield parte senza aprire la finestra. Se non vedi l’icona vicino all’orologio, apri il riquadro delle icone nascoste con la freccia.

- **Apri** con un clic sull’icona oppure con il collegamento sul desktop. Ritrovi la stessa finestra.
- **Nascondi** con la X o con il pulsante di riduzione a icona. La scansione continua. Passa il puntatore sull’icona per controllare lo stato di ClamAV e riapri Shield per leggere il rapporto. Se hai usato Defender, verifica l’esito in Sicurezza di Windows. Shield non occupa un pulsante nella barra delle applicazioni.
- **Esci** con un clic destro sull’icona e scegli **Esci**. Se c’è un’operazione in corso, Shield può chiedere di interromperla oppure aspettare che finisca. L’icona scompare fino alla prossima apertura o al prossimo accesso a Windows.

Puoi cambiare l’avvio automatico da **Impostazioni di Windows → App → Avvio**. I controlli programmati di **Aggiornamenti automatici** sono indipendenti. Se li hai abilitati, Windows può verificare le scadenze anche dopo **Esci**.

Nel banner in alto puoi scegliere **uscorp.it** per visitare il sito o **Seguici su Instagram** per aprire il profilo [@uscorptech](https://www.instagram.com/uscorptech/). Entrambi si aprono nel browser predefinito. Il banner non contatta Instagram all’avvio e non condivide risultati delle scansioni.

## Quale controllo scegliere

| Obiettivo | Dove andare |
| --- | --- |
| Controllare la firma e confrontare l’impronta di un download | **Verifica file → Scegli un file**. Incolla lo SHA-256 pubblicato dal produttore |
| Chiedere a Defender di esaminare un file | **Scansioni → Microsoft Defender → Singolo file**, se disponibile |
| Controllare i file locali sul Desktop e in Download | **Scansioni → ClamAV → Scansione rapida** |
| Controllare una cartella o una chiavetta USB | **Scansioni → ClamAV → Cartella o unità** |
| Esaminare i file accessibili sull’unità di Windows | **Scansioni → ClamAV → Scansione completa** |

Per usare il secondo motore scegli **Attiva ClamAV** e conferma il download. Shield scarica il motore da GitHub e le definizioni antivirus da uscorp.it. Calcola circa 330 MiB di traffico iniziale e lascia libero almeno 1 GiB per l’installazione e gli aggiornamenti.

**Verifica file** calcola lo SHA-256 e controlla la firma digitale incorporata fino a 1 GiB. La verifica della firma usa la cache dei certificati di Windows. Fino a 32 MiB viene richiesto anche un controllo al provider antimalware compatibile con AMSI, se disponibile. Un risultato senza rilevamenti non garantisce che un file sia sicuro.

ClamAV salta i file superiori a 100 MiB, quelli fino a 5 byte, i collegamenti e i file disponibili solo nel cloud. Archivi cifrati, permessi e percorsi troppo lunghi possono impedire l’analisi. Se il rapporto indica problemi o esclusioni, controlla gli elementi interessati con l’antivirus principale. Per le scansioni affidate a Defender, verifica l’esito in **Sicurezza di Windows**.

## Se compare una segnalazione

**Non aprire il file.** Leggi i percorsi indicati nella sessione e scegli **Sicurezza → Apri Sicurezza di Windows** per verificare la segnalazione con l’antivirus principale e gestire l’eventuale quarantena. Archiviare l’avviso in Shield lo nasconde e lascia il file al suo posto. Se hai dubbi, chiedi assistenza prima di eliminare o ripristinare file.

## Aggiornamenti e controlli automatici

Dalla versione 1.0.5 apri **Aggiornamenti** e premi **Verifica** nella riga di Shield. Puoi anche usare **Aggiorna** in alto. Se trovi una nuova versione, premi **Installa** accanto al numero della versione, poi **Installa e riavvia**. Se leggi «Shield è aggiornato», hai già la versione pubblicata. Nella stessa scheda puoi usare **Aggiorna firme** per ClamAV o Microsoft Defender. Windows continua a gestire gli aggiornamenti di Defender.

Trovi queste opzioni in **Aggiornamenti** e in **Impostazioni**.

| Opzione | Funzionamento |
| --- | --- |
| Cerca nuove versioni di Shield | Attiva di norma. Controlla ogni 7 giorni |
| Installa le nuove versioni di Shield | Facoltativa. Richiede la ricerca automatica e la finestra aperta e visibile. L’app si riavvia e Windows può chiederti conferma |
| Aggiorna le firme di ClamAV | Attiva di norma. Dopo l’attivazione del motore controlla le firme ogni 24 ore |
| Controlla anche con Shield chiuso | Preselezionata alla prima installazione. Mentre sei connesso a Windows, un’attività oraria verifica quali controlli sono in scadenza. Può aggiornare le firme e segnalare una nuova versione di Shield alla prossima apertura |

Se disattivi il controllo con l’app chiusa, apri Shield per consentire i controlli automatici. Se le firme giornaliere hanno più di tre giorni compare un avviso. Oltre sette giorni Shield blocca le scansioni ClamAV. Controlla la connessione e scegli **Aggiornamenti → ClamAV → Aggiorna firme**.

Per una **scansione rapida giornaliera** attiva **Impostazioni → Scansioni pianificate → Controlla Download e Desktop ogni giorno**. Questa opzione è separata dai controlli in background. Richiede Shield aperto e visibile, ClamAV attivo e firme recenti.

## Dati locali e rimozione

Shield non invia file o risultati di scansione a Uscorp Tech. Defender e i provider AMSI seguono le proprie impostazioni per i servizi cloud. Il registro conserva sul PC fino a 50 riepiloghi senza nomi e percorsi dei file. Puoi usare **Cronologia → Cancella registro** e disabilitare i salvataggi da **Impostazioni → Dati e privacy**. Archivia separatamente gli avvisi già salvati in **Sicurezza**.

Per rimuovere Shield, scegli **Esci** dal menu dell’icona e poi apri **Impostazioni di Windows → App → Shield → Disinstalla**. Il programma rimuove i propri collegamenti, l’avvio automatico e l’attività pianificata. Se vuoi eliminare il profilo, il registro, le firme e il motore facoltativo, dopo la disinstallazione elimina solo la cartella `%LOCALAPPDATA%\Uscorp\Shield`.

## Lingua e destinazione

Dalla versione 1.1.0 scegli la lingua nella prima schermata e la cartella di installazione prima di procedere. Le quindici lingue sono già incluse. Puoi cambiare lingua dalla pagina Impostazioni di Shield.
