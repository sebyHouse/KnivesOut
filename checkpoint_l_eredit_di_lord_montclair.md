# Checkpoint Progetto: *L'Eredità di Lord Montclair*

Documento di contesto per riprendere lo sviluppo di una web app multiplayer in tempo reale per una serata dal vivo (stile investigativo ottocentesco / *Professor Layton*).

---

## 1. Panoramica & Ambientazione
- **Titolo:** *L'Eredità di Lord Montclair*
- **Data fittizia:** 31 Dicembre 1820 — Tenuta Montclair.
- **Anfitrione (defunto):** Lord Alistair Montclair.
- **Notaio (voce narrante / intermezzo):** Percival Moreland.
- **Giocatori:** Fino a **12 giocatori** + **1 Admin (Regia)** che non gioca ma orchestra la serata e commenta la partita.
- **Struttura:** "Tutti contro tutti" (nessun assassino nascosto, nessun obiettivo segreto separato).

---

## 2. Architettura Tecnica & Asset
- **Frontend:** Single-file `index.html` (HTML + CSS + JS ES Modules, zero build step).
- **Backend / Sync:** **Firebase Realtime Database** (`rooms/{roomCode}`).
- **Hosting:** **GitHub Pages** (branch `main`, root `/`).
- **Persistenza & Riconnessione (requisito critico):**
  - Tutto lo stato vive su Firebase (inclusi i timer salvati come `endTimestamp`).
  - Nessuna cancellazione automatica della stanza (`onDisconnect` aggiorna solo `online: false`).
  - **Giocatori:** auto-riconnessione via `localStorage`; in caso di cambio browser/dispositivo, rientrano inserendo **Codice Stanza + stesso Nome**.
  - **Regia:** creazione stanza con **PIN Regia**; può rientrare da qualsiasi dispositivo con **Codice Stanza + PIN**.
- **Struttura Cartella Immagini (`img/`):**
  - `img/busta.jpg` — Busta chiusa con sigillo "M".
  - `img/notaio.jpg` — Notaio Percival Moreland alla scrivania che legge il testamento.
  - `img/p1.jpg` ... `img/p12.jpg` — Ritratti dei 12 personaggi.

---

## 3. Regole & Meccaniche di Gioco
- **Codici Segreti:**
  - Ogni giocatore riceve un codice di **5 caratteri**: `3 numeri + 2 lettere` oppure `2 numeri + 3 lettere` (mescolati).
  - Eccezione: **Madame Céleste Delacroix (`p4`)** ha **6 caratteri** (`3 numeri + 3 lettere`).
- **Eliminazione (sempre attiva):**
  - Qualsiasi giocatore vivo può tentare in qualunque momento di eliminare un altro giocatore inserendo il suo codice completo. Se corretto, il bersaglio viene eliminato.
- **Doppia Condizione di Vittoria:**
  - Vince chi sopravvive fino a risolvere l'**Enigma Finale** (oppure l'ultimo giocatore rimasto in vita).
- **Struttura del Turno (max 10 turni):**
  1. **Fase Preparatoria:** attivazione delle abilità di preparazione (Finch, Fiona, von Falkenberg, Takahashi, Mei-Ling, Morozov).
  2. **Fase Enigma (90s, risposta aperta, tentativi illimitati):** chi risolve avanza di 1 step verso l'Enigma Finale (**6 step** totali + Enigma Finale come 7° traguardo).
  3. **Fase Gioco:** sfida competitiva tra tutti i vivi. La metà superiore della classifica si salva; gli sconfitti rivelano pubblicamente **1 carattere** del proprio codice.
- **Sprint Finale & Anti-stallo (da implementare):**
  - Quando il primo giocatore raggiunge l'Enigma Finale (Step 6/6), gli altri accedono a un enigma ogni **90 secondi** per raggiungerlo.
  - Se al termine dei 10 turni qualcuno non ha ancora raggiunto l'Enigma Finale, avanza automaticamente di step a intervalli regolari.

---

## 4. Cast dei 12 Personaggi e Abilità

| ID | Nome | Età | Provenienza | Genere | Abilità (Implementazione) |
| :--- | :--- | :-: | :--- | :-: | :--- |
| `p1` | Prof. Nathaniel Finch | 47 | Boston, USA | M | **1x partita (Prep):** scopre privatamente tutti i caratteri numerici del codice di un bersaglio (salvato nel Taccuino). |
| `p2` | Lady Fiona MacLeod | 32 | Edimburgo, Scozia | F | **1x partita (Prep):** cambia 2 caratteri casuali del proprio codice (rimuovendoli anche se pubblici). |
| `p3` | Barone Heinrich von Falkenberg | 67 | Berlino, Impero Tedesco | M | **Max 3x partita (Prep):** scopre privatamente 1 carattere non rivelato di un bersaglio. |
| `p4` | Madame Céleste Delacroix | 56 | Marsiglia, Francia | F | **Passiva:** codice segreto di **6 caratteri** (3 numeri + 3 lettere). |
| `p5` | Lorenzo Visconti | 20 | Venezia, Italia | M | **Passiva (Fine Gioco):** se arriva 1° a un gioco, dimezza il numero di vincitori di quel gioco. |
| `p6` | Dott.ssa Astrid Lindholm | 34 | Stoccolma, Svezia | F | **2x partita (Fine Gioco):** se ha perso, evita di rivelare un carattere del proprio codice. |
| `p7` | Capitano Gabriel Toussaint | 52 | Port-au-Prince, Haiti | M | **1x partita (Enigma):** risolve automaticamente un enigma tramite la sua bussola. |
| `p8` | Lady Beatrice Ashworth | 68 | Londra, Inghilterra | F | **Passiva (Fine Gioco):** in caso di pareggio in un gioco, vince in automatico. |
| `p9` | Visconte Kenjiro Takahashi | 38 | Kyoto, Giappone | M | **Ogni turno (Prep):** probabilità fissa del **15%** di trovare un manufatto e cambiare 1 carattere del proprio codice. |
| `p10` | Mei-Ling Zhou | 29 | Shanghai, Cina | F | **Ogni turno (Prep):** scommette su un giocatore. Se lei vince e lui perde, scopre 1 carattere in più; se lui vince e lei perde, lei rivela 1 carattere in più. |
| `p11` | Principe Dmitrij Morozov | 49 | Mosca, Impero Russo | M | **1x partita (Prep):** cambia 1 carattere casuale nel codice di **tutti** i giocatori vivi. |
| `p12` | Doña Valeria de Mendoza | 31 | Madrid, Spagna | F | **Fine Gioco:** se ha perso, può tentare di sedurre un personaggio maschio salvo (**30%** successo) per scambiare posto in classifica con lui. |

---

## 5. Stato Attuale del Codice (`index.html`)

Tutto il flusso iniziale e il **Turno 1 completo** sono già implementati:
1. **Home & Lobby:** creazione stanza con PIN Regia, join/rejoin giocatori, stato "Pronto".
2. **Introduzione (Busta):** immagine `img/busta.jpg` cliccabile → modale con lettera personalizzata di Percival Moreland.
3. **Personaggi (Prefase + Selezione):** griglia 6×2 con ritratti circolari espandibili (storia, età, città, abilità). Prefase di presentazione + selezione a turni in ordine casuale (sempre consultabili anche fuori turno).
4. **Intermezzo Notaio:** immagine `img/notaio.jpg` + discorso di lettura del testamento con le 4 regole (senza riferimenti espliciti a Delacroix). Audio rimandato a fase successiva.
5. **HUD Giocatore & Taccuino:** mostra avatar, step enigmi, codice personale (con caratteri pubblici evidenziati in rosso), modale **Elimina Giocatore** e modale **Codici & Indizi**.
6. **Console Regia:** telecomando fasi, log eventi recenti, tabella live giocatori (step, codice completo, stato online/vivo) e pulsante **"Mostra Classifica a tutti"** (overlay sincronizzato sui telefoni).
7. **Turno 1 — Fase Preparatoria:** tutte le abilità di preparazione funzionanti.
8. **Turno 1 — Enigma 1 (*Il Sacchetto del Testamento*):** enigma matematico a 90s, risposta numerica aperta `119`, tentativi illimitati + bussola di Toussaint.
9. **Turno 1 — Gioco 1 (*Il Mosaico della Tenuta*):** puzzle rettangolare **7×6** (42 caselle) con 8 pezzi irregolari. Controlli touch dedicati: **tocco/trascinamento sul perno dorato centrale** per spostare il pezzo, **tocco su un'estremità** per ruotarlo di 90°. Timer 2m 30s.
10. **Risultati & Rivelazioni:** calcolo automatico classifica (Lorenzo, Beatrice), finestra abilità post-gioco (Valeria, Astrid) e applicazione rivelazioni + scommessa Mei-Ling.

---

## 6. Prossimi Passi (Da Sviluppare)
- [ ] **Catalogo Enigmi (Turni 2–10) + Enigma Finale:** strutturare un array di enigmi (logica, cifrari, osservazione, matematica) caricati dinamicamente in base al numero del turno.
- [ ] **Catalogo Giochi (Turni 2–10):** progettare e integrare gli altri minigiochi competitivi (digitali su telefono e/o modalità "Gioco dal vivo" con inserimento classifica da Regia).
- [ ] **Logica Sprint Finale & Condizione di Vittoria:** attivazione automatica degli enigmi ogni 90s quando il primo giocatore raggiunge lo Step 6/6, schermata di vittoria finale (per Enigma Finale risolto o ultimo sopravvissuto).
- [ ] **Eventi Preimpostati Regia:** pannello nella Console Regia per innescare colpi di scena / eventi speciali su tutti i telefoni durante la serata.
- [ ] **Strumenti di Emergenza Regia (Override):** modifica manuale step, ripristino giocatore eliminato per errore, reset timer.