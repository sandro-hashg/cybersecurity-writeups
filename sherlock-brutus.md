# Sherlock: Brutus (DFIR)

**Piattaforma:** Hack The Box (Sherlock)
**Difficoltà:** Very Easy
**Focus:** DFIR / Analisi log Linux

## Scenario
Un server Confluence è stato compromesso. Vengono forniti due artefatti: `auth.log` e `wtmp`.

## Analisi e Metodologia
1. **Identificazione dell'attaccante:** Ho analizzato `auth.log` cercando tentativi di login falliti (`Failed password`). Raggruppando per IP sorgente, ho identificato l'IP dell'attaccante e confermato un brute force.
2. **Accesso riuscito:** Ho cercato `Accepted password` nello stesso log, scoprendo che l'account `root` era stato compromesso.
3. **Correlazione con `wtmp`:** `auth.log` registra l'autenticazione, ma `wtmp` registra l'inizio della sessione interattiva. Ho verificato il timestamp del login manuale dell'attaccante in `wtmp`, che era successivo all'autenticazione iniziale.
4. **Persistenza:** Ho notato la creazione di un nuovo utente (`cyberjunkie`) e la sua aggiunta al gruppo `sudo`. Questa attività mappa la tecnica MITRE ATT&CK **T1136.001** (Create Local Account).

## Lezioni Apprese
- La differenza tra `auth.log` (autenticazione) e `wtmp` (sessione) è cruciale per una timeline accurata in DFIR.
- Il brute force è solo l'inizio: la persistenza (nuovi account, sudo) è la fase successiva da monitorare.
- La correlazione tra artefatti trasforma dati grezzi in una storia difensiva.
