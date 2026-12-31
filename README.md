# Uscorp Shield

Software gratuito per Windows 10 e 11 x64. Shield si affianca alla protezione di Windows per verificare i file scaricati e avviare scansioni con ClamAV.

**[Scarica Shield 1.2.0](https://github.com/uscorptech/Shield-Releases/releases/latest)** · [Pagina ufficiale](https://www.uscorp.it/download/shield/) · [Guida all'uso](GUIDA-CLIENTI.md)

![Shield in modalità chiara](anteprima/Shield-chiaro.png)

## Funzioni

- Scansioni su richiesta con il motore ClamAV facoltativo.
- Verifica della firma digitale e dell'impronta SHA-256 dei file.
- Consultazione dello stato della protezione riconosciuta da Windows.
- Area di notifica, avvio all'accesso e scansioni in background quando si nasconde la finestra.
- Controllo degli aggiornamenti del programma e delle definizioni antivirus su uscorp.it.

![Shield in modalità scura](anteprima/Shield-scuro.png)

La protezione in tempo reale è gestita da Microsoft Defender o dall'antivirus riconosciuto da Windows. Il setup richiede la conferma di Windows per installare Shield in Programmi. La versione 1.2.0 è distribuita senza firma Authenticode.

## Integrità del download

File `Shield-Setup-1.2.0.exe`

```
9af40c0b4f2022f567d7db1af811dd867add929d797fc4432e62def46027bd9a
```

Supporto e informazioni sul [sito ufficiale Uscorp Tech](https://www.uscorp.it/contatti/).

© Uscorp Tech.

## Snapdragon e Windows ARM64

Shield 1.2.0 offre una versione ARM64 nativa per Windows 11 sui processori Snapdragon, compreso Snapdragon X, e sugli altri PC ARM64 compatibili. Il programma e il motore ClamAV usano l'architettura ARM64.

- [Scarica Shield ARM64](https://github.com/uscorptech/Shield-Releases/releases/download/v1.2.0/Shield-Setup-1.2.0-arm64.exe)
- [Scarica Shield x64 per Intel e AMD](https://github.com/uscorptech/Shield-Releases/releases/download/v1.2.0/Shield-Setup-1.2.0.exe)
- [Requisiti e installazione](GUIDA-CLIENTI.md)

La versione ARM64 richiede Windows 11, .NET Framework 4.8.1 e Microsoft Edge WebView2 Runtime. Le prove sono state eseguite su Windows ARM64 in un ambiente temporaneo GitHub. Il modello Snapdragon X1-26-100 non è stato provato fisicamente.
