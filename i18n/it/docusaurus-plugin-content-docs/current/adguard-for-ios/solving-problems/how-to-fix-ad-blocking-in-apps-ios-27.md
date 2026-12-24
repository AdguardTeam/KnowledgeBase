---
title: Come risolvere il problema del blocco degli annunci nelle app su iOS 27
sidebar_position: 6
---

:::info

Questo articolo riguarda AdGuard per iOS, un blocco annunci multifunzionale che protegge il tuo dispositivo a livello di sistema. Per vedere in prima persona come funziona, [scarica l'app di AdGuard](https://agrd.io/download-kb-adblock).

:::

Anche con la [protezione DNS](/adguard-for-ios/features/dns-protection/) abilitata, può capitare certe volte di incontrare inserzioni nelle app e nei browser diversi da Safari. Sui dispositivi che eseguono iOS 27 o versioni successive con l'implementazione DNS di _AdGuard_ in modalità _Split-Tunnel_, la funzione di sistema _Connectivity Assist_ può interferire con la protezione DNS.

Poiché questo è un inghippo noto, AdGuard mostra in modo proattivo un dialogo di avviso una tantum — **Assistenza connettività può influire sul bloccaggio delle inserzioni** — quando tutte le seguenti condizioni sono soddisfatte:

- Il dispositivo esegue iOS 27 o versioni successive
- _Protezione DNS_ è abilitata
- _Implementazione DNS_ è impostata su _AdGuard_
- _Modalità tunnel_ è impostata su _Split_
- L'avviso non è stato mostrato o ignorato in precedenza

![Dialogo di avviso di Connectivity Assist](https://cdn.adtidy.org/content/kb/ad_blocker/iOS/connectivity-assist-warning-new.png)

Questo avviso può apparire nella schermata principale, nella schermata _Protezione_ o nella schermata _Protezione DNS_. Indica solo un potenziale conflitto: iOS impedisce alle app di terze parti di leggere i commutatori di sistema, quindi AdGuard non può rilevare se _Assistenza per la connettività_ sia effettivamente attivata. Se hai già chiuso il dialogo, non apparirà più.

:::note

Il bloccaggio delle inserzioni in Safari può continuare a funzionare normalmente anche quando le inserzioni compaiono in altre app. Safari utilizza le regole di blocco dei contenuti direttamente all'interno del browser, che operano indipendentemente dalla protezione DNS e non sono influenzate dall'instradamento della rete dedicata.

:::

## Che cos'è Connectivity Assist e perché è importante

In iOS 27, Apple ha rinominato _Assistenza Wi-Fi_ in _Assistenza connettività_ e l'ha spostata in _Impostazioni_ → _Wi-Fi_. Quando è attivo, consente al tuo dispositivo di utilizzare i dati mobile per integrare il Wi-Fi ogniqualvolta la connessione wireless è lenta o instabile.

Questo meccanismo entra direttamente in conflitto con la protezione DNS. Quando un'app richiede un dominio di inserzione tramite Wi-Fi, la richiesta raggiunge il tunnel locale di AdGuard e viene bloccata come previsto. Tuttavia, poiché non viene restituita alcuna risposta valida, iOS interpreta erroneamente il blocco come un errore di risoluzione della rete dedicata su Wi-Fi. _Connectivity Assist_ interviene quindi e ripete automaticamente la stessa identica richiesta DNS sulla rete dedicata cellulare. In modalità _Split-Tunnel_, questa regressione cellulare svicola completamente il tunnel VPN locale di AdGuard. Di conseguenza, il dominio dell'inserzione viene risolto senza filtri tramite dati mobile e le inserzioni passano.

## Come risolvere questo problema

1. Apri l'app _Impostazioni_ di iOS.
2. Tocca _Wi-Fi_ e assicurati che il Wi-Fi sia attivo.
3. Scorri in basso fino a _Connectivity Assist_ e disattivalo. Se questa opzione non è visibile, assicurati che _Dati mobile_ (o _Cellulare_) sia attivo in _Impostazioni_ affinché appaia il commutatore.
4. Verifica il risultato: apri le app o i siti web in cui apparivano precedentemente le inserzioni per confermare che non vengano più caricate.

:::note

Non utilizzare la schermata _Attività_ per verificare l'aggiustamento. AdGuard registra le richieste DNS bloccate sull'interfaccia Wi-Fi indipendentemente dal fatto che iOS aggiri successivamente il tunnel tramite cellulare. Di conseguenza, l'annotazione _Attività_ mostrerà le richieste bloccate anche quando le inserzioni si stanno caricando attivamente sul tuo dispositivo.

:::

Se le inserzioni passano ancora dopo aver disattivato _Connectivity Assist_, contattaci all'indirizzo [support@adguard.com](mailto:support@adguard.com) in modo da poter diagnosticare il tuo approntamento.

## Alternative e le loro limitazioni

Se preferisci non disabilitare _Connectivity Assist_, certe volte vengono usate altre due configurazioni. Questi sono espedienti con compromessi, non un aggiustamento, e nessuno dei due è un rimpiazzo di pari valore rispetto al disattivarlo.

### Implementazione nativa

Con _Implementazione DNS_ impostata su _Nativo_, il server DNS viene configurato direttamente da iOS anziché da AdGuard. In questa modalità, AdGuard non stabilisce un tunnel VPN locale, il che può ridurre la possibilità che le richieste DNS vengano deviate dal sistema.

Tuttavia, perdi le funzioni basilari della protezione DNS di AdGuard:

- Nessun filtraggio DNS locale
- Nessuna regola DNS personale
- Nessuna statistica sulle richieste DNS in AdGuard

Inoltre, l'implementazione _Nativa_ non funziona mentre una VPN è attiva.

### Full tunnel

In modalità _Full-Tunnel_, tutto il traffico DNS viene instradato attraverso AdGuard anziché filtrato selettivamente. Sebbene ciò possa impedire al traffico di svicolare dal tunnel, comporta notevoli avvertenze:

- La modalità tunnel _Full_ non può funzionare insieme ad altre app VPN — nessun'altra VPN personale può funzionare contemporaneamente.
- Può causare problemi di connessione: se il server DNS scelto non risponde, l'accesso a internet smetterà completamente di funzionare.
- Può influire negativamente su alcune app e servizi, come FaceTime.
