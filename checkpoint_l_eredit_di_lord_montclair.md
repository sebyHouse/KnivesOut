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
- **Regola ferrea al tavolo:** È severamente vietato dire ad alta voce i caratteri degli altri giocatori o sbirciare i telefoni altrui (fondamentale anche per il funzionamento di Toussaint).

---

## 2. Architettura Tecnica & Asset
- **Frontend:** Single-file `index.html` (HTML + CSS + JS ES Modules, zero build step).
- **Backend / Sync:** **Firebase Realtime Database** (`rooms/{roomCode}`).
- **Hosting:** **GitHub Pages** (branch `main`, root `/`).
- **Persistenza & Riconnessione (requisito critico):**
  - Tutto lo stato vive su Firebase (inclusi i timer salvati come `endTimestamp`).
  - Nessuna cancellazione automatica della stanza (`onDisconnect` aggiorna solo `online: false`).
  - **Giocatori:** auto-riconnessione via `localStorage`; in caso di cambio browser/dispositivo, rientrano inserendo **Codice Stanza + stesso Nome**.
  - **Link di invito:** generazione link con `?room=XXXX` che precompila il codice stanza (richiede solo il nome).
  - **Regia:** creazione stanza con **Nome Stanza + PIN Regia**; può rientrare da qualsiasi dispositivo con **Codice Stanza + PIN**.
- **Struttura Cartella Immagini (`img/`):**
  - `img/busta.jpg` — Busta chiusa con sigillo "M".
  - `img/notaio.jpg` — Notaio Percival Moreland alla scrivania che legge il testamento.
  - `img/teca.jpg` — Teca illustrata di Lord Montclair (Gioco 6).
  - `img/p1.jpg` ... `img/p12.jpg` — Ritratti dei 12 personaggi.

---

## 3. Regole & Meccaniche di Gioco
- **Codici Segreti:**
  - Ogni giocatore riceve un codice di **5 caratteri**: `3 numeri + 2 lettere` oppure `2 numeri + 3 lettere` (mescolati).
  - Eccezione: **Madame Céleste Delacroix (`p4`)** ha **6 caratteri** (`3 numeri + 3 lettere`).
- **Eliminazione (Kill):**
  - Ogni giocatore vivo può effettuare **1 solo tentativo di kill verso 1 singolo bersaglio** durante la **Fase 1 (Preparatoria)** di ogni turno (eccezione: **Morozov** può tentarne 2 quando la sua abilità è pronta).
- **Doppia Condizione di Vittoria:**
  - Vince chi sopravvive fino a risolvere l'**Enigma Finale** oppure l'**ultimo giocatore rimasto in vita**.
- **Struttura del Turno (3 Fasi — max 10 turni):**
  1. **Fase 1 — Preparatoria & Kill:** attivazione delle abilità preparatorie + 1 tentativo di kill per giocatore.
  2. **Fase 2 — Gioco:** sfida competitiva tra tutti i vivi (di base senza limite di tempo). I primi `Math.floor(N / 2)` in classifica (approssimato per difetto con numero dispari) **avanzano di +1 step** verso l'Enigma Finale (**6 step** totali + Enigma Finale come 7° traguardo).
  3. **Fase 3 — Enigma:** prova a tempo (max 1 tentativo, 2 per Beatrice). Genera una **classifica basata su correttezza e tempo**:
     - *Ordine:* risposte giuste (dalla più veloce alla più lenta) → tempo scaduto → risposte sbagliate (dalla più lenta alla più veloce, così chi spara a caso subito finisce ultimo).
     - I primi `numWinners = Math.floor(N / 2)` (approssimato per difetto con numero dispari; se il 1° è Lorenzo Visconti `p5`, `Math.max(1, Math.floor(numWinners / 2))`) tengono al sicuro il codice; tutti gli altri rivelano pubblicamente **1 carattere** (salvo Astrid/Toussaint).
- **Fase Finale & Sprint (da implementare in futuro):**
  - Quando un giocatore raggiunge l'Enigma Finale (Step 6/6), se ci sono ancora giochi rimasti gli altri continuano a giocare per raggiungerlo.
  - A giochi esauriti, chi non ha ancora raggiunto il finale attende **1 minuto per ogni step mancante** prima di accedervi.
  - Quando i non-finalisti finiscono un gioco, scatta un **Enigma globale** per tutti (sospendendo temporaneamente l'Enigma Finale per chi ci è già dentro, che dovrà attendere la fine dell'enigma prima di riprendere).
  - Quando tutti i vivi sono all'Enigma Finale, scatta un Enigma globale ogni **2 minuti e 30 secondi** (con countdown di preavviso 10 secondi prima in alto).
  - Al termine di ogni enigma si apre la finestra di kill.

---

## 4. Cast dei 12 Personaggi e Abilità (Bilanciamento Definitivo)

| ID | Nome | Età | Provenienza | Genere | Abilità (Specifica Definitiva) |
| :--- | :--- | :-: | :--- | :-: | :--- |
| `p1` | Prof. Nathaniel Finch | 47 | Boston, USA | M | **1x partita (Prep):** scopre privatamente tutti i caratteri numerici del codice di un bersaglio, **senza conoscerne la posizione**. |
| `p2` | Lady Fiona MacLeod | 32 | Edimburgo, Scozia | F | **1x partita (Prep):** cambia 2 caratteri casuali del proprio codice (rimuovendoli anche se pubblici). |
| `p3` | Barone Heinrich von Falkenberg | 67 | Berlino, Impero Tedesco | M | **Max 3x partita (Prep):** scopre privatamente 1 carattere non rivelato di un bersaglio, **senza conoscerne la posizione**. |
| `p4` | Madame Céleste Delacroix | 56 | Marsiglia, Francia | F | **Passiva:** codice segreto di **6 caratteri** (3 numeri + 3 lettere). |
| `p5` | Lorenzo Visconti | 20 | Venezia, Italia | M | **Passiva (Fine Enigma):** se arriva **1°** nella classifica dell'Enigma, dimezza il numero di vincitori (salvi) di quell'enigma. |
| `p6` | Dott.ssa Astrid Lindholm | 34 | Stoccolma, Svezia | F | **2x partita (Fine Enigma):** se finisce tra gli sconfitti dell'enigma, può evitare di rivelare un carattere del proprio codice. |
| `p7` | Capitano Gabriel Toussaint | 52 | Port-au-Prince, Haiti | M | **3x partita (Automatica — Fine Enigma):** *"Scialuppa di Salvataggio"* — se perde un enigma, si mette al riparo in automatico: nessun suo carattere viene rivelato, ma nella fuga perde di vista gli altri e **non vede alcun carattere rivelato dagli avversari in quel turno**. |
| `p8` | Lady Beatrice Ashworth | 68 | Londra, Inghilterra | F | **Passiva (Enigma):** *"La Vecchia Tutrice"* — ha **2 tentativi** invece di 1 in ogni Enigma. |
| `p9` | Visconte Kenjiro Takahashi | 38 | Kyoto, Giappone | M | **Ogni turno (Prep):** cerca un manufatto per cambiare 1 carattere del proprio codice. Probabilità progressiva: parte dal **20%**, sale di **+15%** ogni turno fallito; appena trova il manufatto si **azzera a 0%** (ripartendo poi a salire di +15% nei turni successivi). |
| `p10` | Mei-Ling Zhou | 29 | Shanghai, Cina | F | **Ogni turno (Prep → Enigma):** scommette su un giocatore per l'**Enigma** del turno. Se lei è tra i salvi e lui perde, scopre 1 carattere in più di lui; se lui è salvo e lei perde, lei rivela 1 carattere in più. |
| `p11` | Principe Dmitrij Morozov | 49 | Mosca, Impero Russo | M | **Attiva (Prep — Cooldown 3 turni):** può effettuare **2 tentativi di kill** nello stesso turno. Parte pronta al Turno 1; se non usata resta disponibile, dopo l'uso si ricarica per 3 turni (al 3° turno successivo è di nuovo pronta). |
| `p12` | Doña Valeria de Mendoza | 31 | Madrid, Spagna | F | **Fine Gioco (35%):** può tentare di manipolare/sedurre **qualsiasi** giocatore vincitore del gioco (senza vincolo di genere). Se ha perso e riesce, scambia posto con lui ottenendo il `+1 step`; se ha già vinto e riesce, fa retrocedere quel vincitore facendo scalare la classifica (il 1° degli sconfitti ottiene il `+1 step`). |

---

## 5. Stato Attuale del Codice (`index.html`)
Tutto il flusso iniziale, il motore dinamico dei turni (con **55 enigmi** e **6 giochi** pronti), la **Console Regia** e la **Modalità Test Sviluppatore** sono già implementati e collegati a Firebase (`knivesout0004`):
- **Catalogo Enigmi già implementati (55 totali, `e1`–`e55`):**
  - 5 enigmi base (`e1`–`e5`: *Il Sacchetto del Testamento*, *Le Quattro Chiavi della Serra*, *I Tre Scrigni dello Studio*, *Le Candele del Salone*, *La Bottiglia e il Tappo*) + 50 nuovi enigmi (`e6`–`e55`: logica, matematica, sequenze, pensiero laterale, indovinelli).
  - **Normalizzazione risposte (`normalizeAnswer`):** trim, maiuscolo, rimozione diacritici/accenti (`NFD`) e gestione sicura dei codici con zero iniziale (`e26` `"042"` con `type="text"` + `inputMode="numeric"`).
  - **Pescaggio casuale senza ripetizioni (`usedEnigmaIds` su Firebase):** la Regia preseleziona automaticamente un enigma casuale inedito, marca `[Già usato]` gli enigmi già giocati, offre il pulsante **"🎲 Pesca Enigma Casuale"** e resetta automaticamente il pool se tutti e 55 risultano esauriti.
  - **Sandbox Sviluppatore:** tutti e 55 gli enigmi sono filtrabili e testabili (con/senza timer o con pescaggio casuale).
- **Catalogo Giochi già implementati (6/10):**
  1. *Il Mosaico della Tenuta* — puzzle 7×6 (42 caselle, 8 pezzi)
  2. *Lo Scacco del Lord* — scacchi lato Nero, matto in 3 (`Ng3+`, `Rh1+`, `Rxf1#`)
  3. *Il Pendolo del Salone* — 3 manche alla cieca (`5s`, `7s`, `10s`), scarto cumulativo
  4. *La Sfera del Caveau* — sliding puzzle 4×6 (*Get the Ball Out! 4*)
  5. *Il Labirinto della Lanterna* — labirinto 25×25 ad alta ramificazione (Growing Tree ibrido 55% Prim / 45% DFS, selezione best-of-5 su lunghezza percorso e incroci, `mazeSeed` condiviso su Firebase), Fog of War con raggio 2.2 caselle per 15s poi espansione graduale fino a ~85s, D-Pad mobile + swipe + tastiera, classifica per tempo d'uscita / BFS `distToExit`
  6. *La Teca di Lord Montclair* — memoria fotografica su `img/teca.jpg` (`30s` osservazione + `10` domande da `10s`)
- **Struttura & Abilità già allineate alla specifica definitiva:**
  1. Nome stanza + link di invito (`?room=XXXX`) in Lobby.
  2. Nuova lettera iniziale di Percival Moreland.
  3. Ordine turno `Prep (+1 Kill, 2 per Morozov) → Gioco (+1 step, Valeria 35% su qualsiasi vincitore) → Enigma (classifica a tempo, Lorenzo 1° dimezza salvi, Beatrice 2 tentativi, Astrid 2x, Toussaint 3x Scialuppa automatica cieca al turno, Mei-Ling scommessa su Enigma)`.
  4. Vittoria automatica per ultimo sopravvissuto (`#view-victory`).
  5. Abilità di Finch (cifre senza posizione), Falkenberg (1 carattere senza posizione), Takahashi (20% +15%/fallimento → reset 0%) e Morozov (Doppia Caccia, cooldown 3 turni) implementate.
  6. **Avvio sincronizzato a 2 step controllato dalla Regia (`gameStarted` / `enigmaStarted`):** schermata regole/attesa prima del VIA del Gioco (area interattiva e immagini bloccate) e schermata cieca prima del VIA dell'Enigma (titolo, testo e timer nascosti ai giocatori, anteprima e cambio rapido disponibili solo in Console Regia; salvataggi e risposte bloccati finché non avviati).

---

## 6. Prossimi Passi (Da Progettare & Sviluppare)
- [x] **Applicazione Fix Struttura & Abilità** su `index.html`.
- [x] **Libreria 55 Enigmi + Normalizzazione + Pescaggio senza ripetizioni (`usedEnigmaIds`)**.
- [ ] **Enigma Finale:** progettare e implementare l'**Enigma Finale** (7° traguardo dopo i 6 step).
- [ ] **Giochi mancanti (7–10):** progettare e integrare gli ultimi 4 minigiochi competitivi.
- [ ] **Logica Sprint Finale & Enigma Globale a intervalli:** implementare la gestione duale finalisti/non-finalisti, penalità 1 min/step, sospensione Enigma Finale e countdown 10s ogni 2m30s.
- [ ] **Eventi Preimpostati Regia & Strumenti di Emergenza (Override).**
