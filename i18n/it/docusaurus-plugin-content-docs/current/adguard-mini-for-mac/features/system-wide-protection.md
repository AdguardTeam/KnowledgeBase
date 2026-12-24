---
title: Protezione per tutto il sistema
sidebar_position: 9
---

A partire dalla versione 3.0, AdGuard Mini per Mac introduce la _Protezione a livello di sistema_, una funzione che blocca inserzioni e tracciatori non solo in Safari, ma anche nelle altre app sul tuo Mac.

La funzione è disponibile agli utenti in possesso di una licenza AdGuard. Puoi [acquistare subito una licenza](https://adguard.com/license.html) o fare clic su _Prova gratuita_ in _Protezione avanzata_ per iniziare una prova gratuita di 14 giorni.

:::caution

_La protezione a livello di sistema_ è una funzione sperimentale. Può non funzionare per tutti a causa di un [errore non risolto da parte di Apple](https://developer.apple.com/forums/thread/848364). Una volta che la funzione sarà stabile per tutti, la renderemo una parte basilare di AdGuard Mini.

:::

La funzione non opera correttamente su alcune versioni di macOS, incluse **26.7.2** e **27.2**. Se utilizzi **macOS 26.0 e 27.0**, puoi provare la _Protezione a livello di sistema_ come al solito. Tieni presente che se la _Protezione a livello di sistema_ opera correttamente su macOS 27.0, molto probabilmente smetterà di funzionare dopo l'aggiornamento a macOS 27.2. Tieni presente questo prima di aggiornare il tuo sistema.

Nella versione di rilascio, la _Protezione a livello di sistema_ è nascosta per impostazione prescelta. Per mostrarlo, vai su _Impostazioni_ → _Varie_ e attiva _Mostra protezione a livello di sistema (Sperimentale)_. La versione beta lo mostra sempre.

![Commutatore sperimentale](https://cdn.adtidy.org/content/release_notes/ad_blocker/mini_for_mac/v3.0/swp-experimental-toggle.png)

## Come funziona

La _Protezione a livello di sistema_ si basa sul [**filtro URL**](https://developer.apple.com/documentation/networkextension/filtering-traffic-by-url) di Apple, un'API di filtraggio di sistema utilizzata per il filtraggio del traffico a livello di sistema. Ecco come funziona.

Per prima cosa, macOS controlla un URL rispetto a un filtro bloom — un prefiltro memorizzato sul tuo Mac che si aggiorna nelle retrovie. La maggior parte degli indirizzi viene autorizzata localmente, senza alcuna richiesta di rete dedicata per il controllo stesso.

Se il prefiltro trova una possibile corrispondenza, macOS chiede un verdetto al server di AdGuard utilizzando il Private Information Retrieval (PIR). Questo metodo consente al tuo Mac di richiedere dati dal server senza rivelare quale indirizzo esatto ha richiesto. La richiesta non può essere collegata al tuo profilo o dispositivo. Se il server non risponde, la pagina si carica normalmente.

Puoi leggere [un'analisi dettagliata dell'approccio di Apple al filtraggio a livello di sistema](https://adguard.com/en/blog/apple-url-filter-system-wide-filtering-api.html) sul nostro blog.

## Come attivare la Protezione a livello di sistema

Troverai _Protezione a livello di sistema_ sotto _Protezione avanzata_ nell'app AdGuard Mini. Per abilitarlo, commuta l'attivatore su on.

![Protezione a livello di sistema](https://cdn.adtidy.org/content/release_notes/ad_blocker/mini_for_mac/v3.0/system-wide-protection.png)

Quando abiliti per la prima volta la _Protezione a livello di sistema_, riceverai una richiesta di installare il filtro URL sul tuo computer. Clicca su _Installa_, dopodiché apparirà un messaggio di sistema che richiederà di aggiungere le configurazioni dei filtri. Questo è il comportamento standard di macOS. AdGuard non vede né memorizza nessuno di questi dati.

![La protezione a livello di sistema richiede un filtro URL](https://cdn.adtidy.org/content/release_notes/ad_blocker/mini_for_mac/v3.0/install-screen.png)

Dopo aver installato il filtro URL, la _Protezione a livello di sistema_ rimarrà attiva per impostazione prescelta. Se desideri disattivarlo, commuta su disattivato l'attivatore _Protezione a livello di sistema_ in _Protezione avanzata_.

Puoi anche cliccare sul menu' contestuale nell'angolo in alto a destra (⋮) e selezionare _Rimuovi filtro URL_. Se desideri reimpostare il filtro senza eliminarlo per risolvere gli inghippi di connessione, scegli _Reimposta memoria temporanea_.

È anche possibile disabilitare il filtro URL nelle _Impostazioni di sistema_ del tuo Mac → _Rete dedicata_ → _VPN e filtri_ → _Filtri e proxy_. Cambia _Abilitato_ in _Disabilitato_ nel _menu' Stato_. AdGuard Mini disattiverà quindi automaticamente la _Protezione a livello di sistema_.

## Livelli di protezione

Esistono tre livelli di protezione tra cui scegliere. _Essenziale_ è selezionato in modo prescelto.

- _Essenziale_ — blocca inserzioni e tracciatori
- _Sicuro_ — blocca inserzioni, tracciatori, phishing e malware
- _Famiglia_ — blocca inserzioni, tracciatori, phishing, malware e contenuti per adulti

![Tre livelli di protezione](https://cdn.adtidy.org/content/release_notes/ad_blocker/mini_for_mac/v3.0/levels-of-protection.png)

## Risoluzione problemi

### La protezione a livello di sistema non funziona su macOS 27.2

Questo è causato da un [errore non risolto da parte di Apple](https://developer.apple.com/forums/thread/848364). Per questo motivo, la _Protezione a livello di sistema_ è attualmente una funzione sperimentale. Funziona su macOS 26 e 27.0, ma può non funzionare correttamente su macOS 27.2 beta. Se utilizzi una versione precedente di macOS, ti consigliamo di mantenerla finché Apple non sistema l'errore.

### La protezione a livello di sistema non funziona con ogni app o browser

La copertura dipende da come ciascuna app gestisce le richieste di rete dedicata, quindi alcune app possono non essere filtrate. Si tratta di una limitazione da parte di Apple.

I browser basati su Chromium, come Chrome, Edge, Opera e Brave, usano il proprio codice di rete invece dei framework di Apple, quindi il filtro URL non può controllare le loro richieste.

### La protezione a livello di sistema non si attiva

- **Il tuo Mac esegue una versione precedente di macOS.** Il filtro URL di Apple richiede macOS 26 Tahoe o versioni successive. Nelle versioni precedenti, l'impostazione è disabilitata e l'app ti chiede di _Aggiorna a macOS Tahoe 26 o versioni successive_.
- **Il tuo profilo non è gestito.** _La protezione a livello di sistema_ funziona solo con il primo profilo utente creato su un Mac. Se il tuo profilo è stato aggiunto in seguito, l'impostazione è disabilitata e mostra _Non gestito su questo profilo Mac_. Verifica [Posso modificare l'ID utente del mio profilo Mac?](/adguard-mini-for-mac/features/system-wide-protection/#can-i-change-my-mac-accounts-user-id) sottostante.
- **L'impostazione è nascosta.** Nella versione di rilascio, la _Protezione a livello di sistema_ è nascosta per impostazione prescelta. Vai su _Impostazioni_ → _Varie_ e attiva _Mostra protezione a livello di sistema (Sperimentale)_.
- **Sei sulla versione gratuita.** Per utilizzare _Protezione a livello di sistema_, [acquista una licenza AdGuard](https://adguard.com/license.html) o clicca su _Prova gratuita_ in _Protezione avanzata_ per iniziare una prova gratuita di 14 giorni.

### Posso modificare l'ID utente del mio profilo Mac?

Si. _Protezione a livello di sistema_ funziona solo con il primo profilo utente creato su un Mac con l'ID utente (UID) 501. Se il tuo Mac ha più di un profilo, o se hai migrato il tuo profilo da un Mac precedente, il tuo UID potrebbe essere diverso. Segui le fasi sottostanti per controllare il tuo UID e, se necessario, liberare il 501 e assegnarlo al tuo profilo.

:::warning

Questa è un'operazione avanzata e rischiosa. Farlo solo se non si ha altra scelta. Liberare l'UID 501 significa eliminare un profilo esistente e crearne uno nuovo da Terminale. Se qualcosa va storto, questo può causare la perdita permanente di dati. Fai una copia di tutti i dati sul tuo Mac prima di procedere.

:::

1. **Controlla il tuo UID attuale.** Apri Terminal, digita `id -u` e premi Invio. Se il risultato è 501, il tuo profilo ha già l'UID corretto. Non è necessario fare altro.

2. **Scopri chi ha l'UID 501.** Se il tuo UID non è 501, esegui questo comando:

    ```bash
    dscacheutil -q user -a uid 501 | grep -E '^(name|uid|gecos):'
    ```

   Questo mostra il nome utente, l'UID e il nome completo di quel profilo. Assicurati di non aver bisogno di qualunque file da esso, o fanne una copia di backup prima di continuare.

3. **Elimina il profilo con UID 501.** Mentre sei connesso al tuo profilo amministratore, apri _Impostazioni di sistema_ → _Utenti e gruppi_, seleziona il profilo della fase 2 ed eliminalo. Quando macOS chiede cosa fare con la sua cartella iniziale, scegli _Salva la cartella iniziale in un’immagine disco_ — questo conserva i file del profilo nel caso in cui servano in seguito.

4. **Crea un nuovo profilo con UID 501.** Esegui il seguente comando, rimpiazzando `nome utente` e `Nome Cognome` con i dettagli desiderati:

    ```bash
    sudo sysadminctl -addUser username \
      -fullName "Name Surname" \
      -password - \
      -admin \
      -UID 501
    ```

   `-password -` fa sì che Terminal avvii un'interazione per richiedere la parola d'accesso in modo interattivo; `-admin` assegna al nuovo profilo i diritti di amministratore.

5. **Verifica la modifica.** Accedi al nuovo profilo, quindi controlla nuovamente l'UID: apri Terminale, digita `id -u` e premi Invio. Il risultato ora dovrebbe essere 501.
