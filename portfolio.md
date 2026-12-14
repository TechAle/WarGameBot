---
name: WarGameBot
tagline: Due browser headless che si coordinano su un socket
description: Studio di automazione con due istanze di Firefox headless pilotate da Selenium, che si sfidano e si sincronizzano su un socket locale, con attese esplicite e limiti ai tentativi invece di sleep.
highlight: Selenium · 2 processi · sincronizzazione
stack:
  linguaggi: [Python]
  automazione: [Selenium, BeautifulSoup]
types: [tool, automation, concorrenza]
priority: 4
status: finished
start_date: 2023-09
end_date: 2023-09
---

Due browser headless che si coordinano su un socket per giocare la stessa partita, con attese esplicite e limiti ai tentativi.

## Contesto

Volevo capire fino a dove si può spingere Selenium su un'interfaccia vera, non su una pagina di prova: attese esplicite, pulsanti che si abilitano dopo il caricamento. La parte interessante non è cliccare: è far collaborare due processi indipendenti, ognuno con il suo browser, che devono creare e raggiungere la stessa partita senza aspettarsi a vicenda.

Va detto: automatizzare un gioco viola le sue regole. L'ho scritto per studiare il browser, non per usarlo su un account che conta.

## Il mio ruolo

Progetto personale, interamente mio: lo script, il protocollo di sincronizzazione tra i due browser e la gestione degli errori.

## Cosa fa

- **Due account, due browser**: apre due istanze di Firefox headless e fa il login su ognuna.
- **Coordina i processi**: il primo bot apre un socket su `localhost`, il secondo si collega, così sanno quando la partita esiste e quando entrare.
- **Conduce la partita**: crea lo scontro, attende che ogni schermata sia pronta, clicca e porta la partita alla fine.
- **Si riprende dagli errori**: se un elemento non diventa cliccabile, dopo un numero limitato di tentativi lancia un'eccezione che ferma il ciclo e lo fa ripartire, invece di restare bloccato.

## Architettura

`main.py` avvia `BotManager`, che legge l'elenco degli account e costruisce un `Bot` per ciascuno. Ogni `Bot` possiede un WebDriver e sa fare login, creare una partita e terminarla; il primo fa anche da server sulla porta 9099, gli altri si collegano.

Le attese sono esplicite: prima di ogni click si aspetta che l'elemento esista e sia abilitato, e un click che continua a fallire solleva `tooManyRetriesException`, che interrompe il ciclo e lo riavvia dal principio.

## Scelte tecniche

- **Barriera di sincronizzazione**: il primo bot non comincia finché tutti i client non sono connessi al socket. Senza quella barriera, uno crea la partita mentre l'altro è ancora al login, e il secondo entra in una stanza che non esiste ancora.
- **L'URL viaggia sul canale**: chi crea la partita la comunica agli altri sul socket, quindi l'unico stato condiviso è il messaggio. Nessun file, nessun database, nessun accordo implicito.
- **Attese sulla condizione, non sul tempo**: `WebDriverWait` con una lambda che controlla lo stato reale del pulsante, invece di `sleep` a caso. È la differenza tra uno script che funziona e uno che funziona a volte.
- **Limite ai tentativi**: ogni click ha un tetto di retry, e superarlo è un errore esplicito. Uno script che riprova per sempre sembra funzionare mentre è bloccato.
- **Riavvio pulito**: quando qualcosa si rompe, il ciclo uccide i processi di Firefox e riparte da zero, perché lo stato del browser dopo un errore non è affidabile.

## Stato e limiti

Il progetto è fermo dal 2023 e non è mantenuto: il gioco è cambiato e gli identificativi degli elementi probabilmente non esistono più.

I limiti: dipende dalla struttura HTML della pagina, quindi si rompe a ogni restyling; richiede Firefox e geckodriver; e non ha test, perché verificarlo significava farlo girare su un gioco reale.
