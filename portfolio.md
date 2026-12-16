---
name: "FaceLand: catalogo oggetti"
tagline: Cercare gli oggetti di un gioco, senza API
description: Strumento statico in JavaScript che estrae il catalogo degli oggetti dal bundle del gioco e permette di filtrarlo per rarità, livello, drop e statistiche, con un builder per confrontare le combinazioni.
highlight: Estrazione dal bundle · filtri · nessun backend
stack:
  linguaggi: [JavaScript]
types: [frontend, tool, game, web-scraping]
priority: 4
status: finished
start_date: 2025-04
end_date: 2025-05
---

Un catalogo interrogabile degli oggetti di FaceLand, estratto dal bundle del gioco e filtrabile per rarità, livello e statistiche.

## Contesto

FaceLand ha centinaia di oggetti, tra armi, armature e gioielli, ognuno con statistiche, rarità, requisiti e intervalli di drop. Non esiste un'API pubblica, e trovare un oggetto con certe caratteristiche significa aprire il gioco e guardare le schede una per una.

Ho scritto uno strumento statico che prende i dati da dove sono e li rende interrogabili: filtri per rarità, livello, drop e statistiche, e un builder per confrontare le combinazioni.

## Il mio ruolo

Progetto personale, interamente mio: estrazione dei dati, modello, filtri, builder e interfaccia.

## Screenshot

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/TechAle/facelandbuilder/main/docs/screenshots/catalogo.jpg" alt="Catalogo degli oggetti con statistiche" width="430"></td>
    <td><img src="https://raw.githubusercontent.com/TechAle/facelandbuilder/main/docs/screenshots/filtri.jpg" alt="Pannello dei filtri" width="430"></td>
  </tr>
</table>

## Cosa fa

- **Estrae il catalogo dal gioco**: legge il bundle del gioco, isola gli array di oggetti e li trasforma in un modello utilizzabile.
- **Filtri**: tipo, rarità, gruppo, nome, descrizione, livello minimo e massimo, intervallo di drop e intervalli delle statistiche.
- **Ordinamento**: si sceglie la statistica e si ordina il catalogo per quel valore.
- **Builder**: una seconda pagina per comporre e confrontare gli oggetti.
- **Tema chiaro e scuro**, con la preferenza salvata nel browser.

## Architettura

HTML, CSS e JavaScript senza framework, due pagine statiche: il catalogo e il builder. `loader.js` scarica la pagina del gioco, trova lo script principale, lo scarica e isola i blocchi di dati; `filters.js` filtra e ordina; `builder.js` gestisce la composizione; `common.js` tiene le funzioni condivise.

Il modello dell'oggetto viene costruito dal contenuto del gioco: nome, rarità, tipo, statistiche con minimo e massimo, drop come intervallo e requisiti di livello, che a volte sono scritti nella descrizione e vanno estratti dal testo.

## Scelte tecniche

- **Nessun backend**: i dati vivono nel frontend del gioco, e da lì li prendo. Niente server da mantenere e niente cache da invalidare.
- **Estrazione per string surgery**: il bundle non espone un'API, quindi cerco il pattern `JSON.parse` e isolo l'array, senza eseguire codice di terzi nella mia pagina.
- **Drop come intervallo**: il dato è un valore base più o meno un range, e il filtro confronta gli intervalli, non i valori puntuali.
- **Livello estratto dal testo**: quando il requisito non è un campo, si legge dalla descrizione, quindi il parser deve gestire le forme con cui il gioco lo scrive.

## Stato e limiti

Funziona finché il gioco non cambia il formato del bundle: se cambia la struttura, il parser va aggiornato. È uno strumento personale e non ufficiale, senza backend e senza account.
