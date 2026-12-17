# Microsoft Rewards Automator (C# & Selenium)

Un'applicazione scritta in **C#** che utilizza **Selenium WebDriver** per automatizzare la raccolta giornaliera dei punti su Microsoft Rewards. Progettata con supporto **multi-account** e **multithreading** per eseguire più sessioni contemporaneamente in totale indipendenza.

---

## Funzionalità principali
* **Automazione completa:** Raccoglie i punti completando le **task giornaliere** disponibili e gestisce le **ricerche su Bing** attraverso l'emulazione dedicata di **Microsoft Edge Mobile** e **Microsoft Edge Desktop** e per massimizzare i punti ottenibili.
* **Supporto Multi-Account:** Gestione semplice di più account tramite file di configurazione esterno.
* **Esecuzione Multithreading:** Elabora più account in parallelo sfruttando i thread configurabili dall'utente, riducendo drasticamente i tempi di attesa.
* **Ritardi casuali (Human-like delays):** Intervalli di attesa randomizzati tra le ricerche per simulare il comportamento umano.
* **Logging:** Output chiaro in console per monitorare lo stato e gli eventuali errori di ogni thread.

---

## Prerequisiti

* [.NET 8.0 SDK](https://dotnet.microsoft.com/download) (o versione successiva)
* [Google Chrome](https://www.google.com/chrome/) o [Microsoft Edge](https://www.microsoft.com/edge) installati
* Driver WebDriver compatibile (gestito automaticamente da Selenium Manager nelle versioni recenti)

---

## Installazione e configurazione

1. **Clona il repository:**
   ```bash
   git clone https://github.com/tuo-username/microsoft-rewards-automator.git
   cd microsoft-rewards-automator
   ```

2. **Ripristina i pacchetti NuGet e compila:**
   ```bash
   dotnet restore
   dotnet build --configuration Release
   ```

3. **Configura gli account:**
   Crea o modifica il file `credentials.json` nella cartella principale:
   ```json
   {
         "mail": "password",
         "mail2": "password2"
   }
   ```

---

## Utilizzo

Esegui il programma dalla riga di comando:

```bash
dotnet run --configuration Release
```

---

## Disclaimer

Questo progetto è stato sviluppato esclusivamente a **scopo didattico** per dimostrare l'utilizzo di Selenium WebDriver e della programmazione concorrente (multithreading) in C#. L'uso di bot o strumenti di automazione potrebbe violare i [Termini di Servizio di Microsoft](https://www.microsoft.com/it-it/servicesagreement/) e comportare la sospensione degli account. L'autore non si assume alcuna responsabilità per l'uso improprio del software.

---

## Licenza

Distribuito sotto licenza **MIT**. Vedi il file `LICENSE` per maggiori informazioni.
