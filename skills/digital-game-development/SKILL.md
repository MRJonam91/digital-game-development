---
name: digital-game-development
description: Usala per progettare o implementare il core loop di un videogioco, creare una vertical slice giocabile, sviluppare progressione, controlli e salvataggi, o verificare gameplay e release.
---

# Digital Game Development

Parti da build, piattaforma, pubblico e ciclo giocabile attuale. Segui le convenzioni del repository e i vincoli di design. Per migliorare il gioco definisci cosa deve poter fare il giocatore, quale risposta riceve e cosa può cambiare alla prossima decisione.

| Modalità | Consegna |
| --- | --- |
| Loop e vertical slice | Un percorso giocabile dall'ingresso all'esito, con azione, feedback, conseguenze e riavvio |
| Sistemi e progressione | Transizioni, invarianti, recupero dagli errori, parametri verificabili e casi di prova |
| Playtest | Osservazioni per build e piattaforma, errori riproducibili, note su controlli, ritmo e accessibilità |
| Release | Build identificata, prove sul normale ingresso, compatibilità, superficie pubblicata e recupero applicabile |

1. Collega ogni modifica al ciclo di gioco o a un problema riprodotto. Usa asset provvisori e sistemi esistenti per provare prima il percorso. Per giochi originali, crea regole, livelli, testi e asset propri o autorizzati.
2. Per sistemi deterministici, conserva seed, input e stato iniziale e verifica il risultato. Prova dal normale ingresso almeno un percorso completo, inclusi feedback, sconfitta o conclusione, riavvio e dispositivi interessati. Misura tempi o prestazioni su hardware dichiarato quando incidono sulla giocabilità.
3. Se tocchi salvataggi, usa campioni della build distribuita e un profilo pulito. Confronta lo stato prima e dopo caricamento, modifica, salvataggio e riavvio. Prova input corrotto o versione ignota e verifica il recupero senza sovrascrivere il dato originale durante un errore.
4. Per un rilascio autorizzato, controlla la build di destinazione, percorso base o routing, asset e primo avvio. Esegui smoke test anche sulla destinazione dopo la pubblicazione. Riporta i limiti della copertura e il risultato del controllo post-rilascio.

Per migrazioni, simulazioni o QA di una build web leggi [Verifica di una build](references/build-verification.md).
