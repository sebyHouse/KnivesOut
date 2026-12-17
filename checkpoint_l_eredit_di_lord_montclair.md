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
- **Backend / Sync:** **Firebase Realtime Database** (`rooms/{roomCode}`, progetto `knivesout0004`).
- **Hosting:** **GitHub Pages** (branch `main`, root `/`).
- **Persistenza & Riconnessione (requisito critico):**
  - Tutto lo stato vive su Firebase (inclusi i timer salvati come `endTimestamp`).
  - Nessuna cancellazione automatica della stanza (`onDisconnect` aggiorna solo `online: false`).
  - **Giocatori:** auto-riconnessione via `localStorage`; in caso di cambio browser/dispositivo, rientrano inserendo **Codice Stanza + stesso Nome**.
  - **Link di invito:** generazione link con `?room=XXXX` che precompila il codice stanza (richiede solo il nome).
  - **Regia:** creazione stanza con **Nome Stanza + PIN Regia**; può rientrare da qualsiasi dispositivo con **Codice Stanza + PIN**.
- **Modalità Test Sviluppatore (Sandbox):** sbloccabile con `?dev=<token>` (o in locale) per testare tutti i giochi e i 55 enigmi senza scrivere su Firebase.
- **Struttura Cartella Immagini (`img/`):**
  - `img/busta.jpg` — Busta chiusa con sigillo "M".
  - `img/notaio.jpg` — Notaio Percival Moreland alla scrivania che legge il testamento.
  - `img/teca.jpg` — Teca illustrata di Lord Montclair (Gioco 6).
  - `img/studio360.jpg`, `img/studio360_no_lente.jpg` & `img/studio360_con_fascio.jpg` — Foto panoramiche equirettangolari 360° dello Studio di Lord Montclair (stato iniziale, dopo raccolta lente e con fascio di luce rifratto dal lampadario, con fallback silenzioso).
  - `img/scrivania_con_lente.jpg` & `img/scrivania_senza_lente.jpg` — Zoom interattivo verticale `9:16` della Scrivania (busta sigillata + lente raccoglibile).
  - `img/mappa_mondo_1905.jpg` — Mappa equirettangolare d'epoca (senza etichetta Falkland) applicata al Globo 3D del Mappamondo (con fallback procedurale automatico).
  - `img/cassetto_chiuso.jpg`, `img/cassetto_serratura.jpg`, `img/cassetto_con_cavallino.jpg` & `img/cassetto_vuoto.jpg` — Flusso zoom verticale `9:16` in 2 passaggi del Mobile con Cassetto (mobile chiuso → macro serratura d'ottone → cassetto aperto con raccolta Cavallino di legno).
  - `img/camino_acceso.jpg` & `img/camino_con_lancetta.jpg` — Zoom interattivo verticale `9:16` del Camino (combustione Cavallino di legno con conferma + raccolta Lancetta d'ottone tra le ceneri).
  - `img/libreria_chiusa.jpg`, `img/libreria_con_prisma.jpg` & `img/libreria_vuota.jpg` — Zoom verticale `9:16` della Libreria (13 enciclopedie cliccabili sui 4 scaffali con supporto lente `2.5×` → sequenza `III - IX - VI - IV - X` → raccolta Prisma di cristallo 💎).
  - `img/lampadario_vuoto.jpg` & `img/lampadario_con_prisma.jpg` — Zoom verticale `9:16` del Lampadario (incastro triangolare in ottone per il Prisma di cristallo → attiva il fascio di luce nella stanza 360°).
  - `img/quadro_paesaggio.jpg` & `img/quadro_paesaggio_illuminato.jpg` — Zoom verticale `9:16` dell'Incisione del Paesaggio sopra il mappamondo (con supporto lente `2.5×`; illuminata dal prisma rivela `17 APRILE 1740 — 15:45`).
  - `img/pendolo_quadrante.jpg`, `img/pendolo_sportello_chiave.jpg` & `img/pendolo_sportello_vuoto.jpg` — Zoom verticale `9:16` dell'Orologio a Pendolo (inserimento lancetta delle ore, regolazione manuale ore/minuti + data `17 APRILE 1740`, apertura sportello inferiore e raccolta Chiave dello Studio 🔑).
  - `img/quadro_charles.jpg`, `img/quadro_clara_ovale.jpg`, `img/quadro_eleanor.jpg`, `img/quadro_alistair.jpg`, `img/quadro_edward.jpg` — I 5 ritratti verticali `9:16` in ordine cronologico (`1742`, `1765`, `1788`, `1815`, `1848`) con lente d'ingrandimento dinamica `2.5×` che rivela i numeri romani nascosti (`III - IX - VI - IV - X`).
  - `img/p1.jpg` ... `img/p12.jpg` — Ritratti dei 12 personaggi.

---

## 3. Regole & Meccaniche di Gioco
- **Codici Segreti:**
  - Ogni giocatore riceve un codice di **5 caratteri**: `3 numeri + 2 lettere` oppure `2 numeri + 3 lettere` (mescolati).
  - Eccezione: **Madame Céleste Delacroix (`p4`)** ha **6 caratteri** (`3 numeri + 3 lettere`).
- **Eliminazione (Kill):**
  - Ogni giocatore vivo può effettuare **1 solo tentativo di kill verso 1 singolo bersaglio** durante la **Fase 1 (Preparatoria)** di ogni turno (eccezione: **Morozov** può tentarne 2 quando la sua abilità è pronta).
- **Controllo Avvio Regia a 2 Step (Giochi & Enigmi):**
  - **Giochi (`gameStarted`):** prima del VIA della Regia (`gameStarted: false`), i giocatori vedono **solo il titolo e la spiegazione/regole** del gioco (area interattiva e immagini nascoste/bloccate). Al clic su **▶ Avvia Gioco (VIA per tutti)** il gioco si sblocca simultaneamente.
  - **Enigmi (`enigmaStarted`):** prima del VIA della Regia (`enigmaStarted: false`), i giocatori vedono **solo una schermata di attesa cieca** (né titolo né testo visibili), mentre la Regia vede anteprima/durata/risposta e può cambiare enigma. Al clic su **▶ Svela e Avvia Enigma (VIA per tutti)** testo e timer partono simultaneamente.
- **Regola Vincitori (Giochi ed Enigmi):**
  - Sia nei Giochi che negli Enigmi vincono esattamente i primi **`Math.floor(N / 2)`** giocatori in classifica (metà superiore, approssimata per difetto se dispari).
- **Doppia Condizione di Vittoria:**
  - Vince chi sopravvive fino a risolvere l'**Enigma Finale** oppure l'**ultimo giocatore rimasto in vita** (vittoria automatica `#view-victory` già implementata).
- **Struttura del Turno (3 Fasi — max 10 turni):**
  1. **Fase 1 — Preparatoria & Kill:** attivazione delle abilità preparatorie + 1 tentativo di kill per giocatore.
  2. **Fase 2 — Gioco:** sfida competitiva tra tutti i vivi. I primi `Math.floor(N / 2)` **avanzano di +1 step** verso l'Enigma Finale (**6 step** totali + Enigma Finale come 7° traguardo).
  3. **Fase 3 — Enigma:** prova a tempo (max 1 tentativo, 2 per Beatrice). Genera una **classifica basata su correttezza e tempo**:
     - *Ordine:* risposte giuste (dalla più veloce alla più lenta) → tempo scaduto → risposte sbagliate (dalla più lenta alla più veloce, così chi spara a caso subito finisce ultimo).
     - I primi `Math.floor(N / 2)` sono salvi; tutti gli altri rivelano pubblicamente **1 carattere** del proprio codice (salvo Astrid/Toussaint).
- **Fase Finale & Sprint (da implementare in futuro):**
  - Quando un giocatore raggiunge l'Enigma Finale (Step 6/6), se ci sono ancora giochi rimasti gli altri continuano a giocare per raggiungerlo.
  - A giochi esauriti, chi non ha ancora raggiunto il finale attende **1 minuto per ogni step mancante** prima di accedervi.
  - Quando i non-finalisti finiscono un gioco, scatta un **Enigma globale** per tutti (sospendendo temporaneamente l'Enigma Finale per chi ci è già dentro, che dovrà attendere la fine dell'enigma prima di riprendere).
  - Quando tutti i vivi sono all'Enigma Finale, scatta un Enigma globale ogni **2 minuti e 30 secondi** (con countdown di preavviso 10 secondi prima in alto).
  - Al termine di ogni enigma si apre la finestra di kill.

---

## 4. Cast dei 12 Personaggi e Abilità (Bilanciamento Definitivo — Implementato)

| ID | Nome | Età | Provenienza | Genere | Abilità (Specifica Definitiva) |
| :--- | :--- | :-: | :--- | :-: | :--- |
| `p1` | Prof. Nathaniel Finch | 47 | Boston, USA | M | **1x partita (Prep):** scopre privatamente tutti i caratteri numerici del codice di un bersaglio, **senza conoscerne la posizione**. |
| `p2` | Lady Fiona MacLeod | 32 | Edimburgo, Scozia | F | **1x partita (Prep):** cambia 2 caratteri casuali del proprio codice (rimuovendoli anche se pubblici). |
| `p3` | Barone Heinrich von Falkenberg | 67 | Berlino, Impero Tedesco | M | **Max 3x partita (Prep):** scopre privatamente 1 carattere non rivelato di un bersaglio, **senza conoscerne la posizione**. |
| `p4` | Madame Céleste Delacroix | 56 | Marsiglia, Francia | F | **Passiva:** codice segreto di **6 caratteri** (3 numeri + 3 lettere). |
| `p5` | Lorenzo Visconti | 20 | Venezia, Italia | M | **Passiva (Fine Enigma):** se arriva **1°** nella classifica dell'Enigma, dimezza il numero di vincitori (salvi) di quell'enigma (`Math.max(1, Math.floor(numWinners / 2))`). |
| `p6` | Dott.ssa Astrid Lindholm | 34 | Stoccolma, Svezia | F | **2x partita (Fine Enigma):** se finisce tra gli sconfitti dell'enigma, può evitare di rivelare un carattere del proprio codice. |
| `p7` | Capitano Gabriel Toussaint | 52 | Port-au-Prince, Haiti | M | **3x partita (Automatica — Fine Enigma):** *"Scialuppa di Salvataggio"* — se perde un enigma, si mette al riparo in automatico: nessun suo carattere viene rivelato, ma nella fuga perde di vista gli altri e **non vede alcun carattere rivelato dagli avversari in quel turno**. |
| `p8` | Lady Beatrice Ashworth | 68 | Londra, Inghilterra | F | **Passiva (Enigma):** *"La Vecchia Tutrice"* — ha **2 tentativi** invece di 1 in ogni Enigma. |
| `p9` | Visconte Kenjiro Takahashi | 38 | Kyoto, Giappone | M | **Ogni turno (Prep):** cerca un manufatto per cambiare 1 carattere del proprio codice. Probabilità progressiva: parte dal **20%**, sale di **+15%** ogni turno fallito; appena trova il manufatto si **azzera a 0%** (ripartendo poi a salire di +15% nei turni successivi). |
| `p10` | Mei-Ling Zhou | 29 | Shanghai, Cina | F | **Ogni turno (Prep → Enigma):** scommette su un giocatore per l'**Enigma** del turno. Se lei è tra i salvi e lui perde, scopre 1 carattere in più di lui; se lui è salvo e lei perde, lei rivela 1 carattere in più. |
| `p11` | Principe Dmitrij Morozov | 49 | Mosca, Impero Russo | M | **Attiva (Prep — Cooldown 3 turni):** può effettuare **2 tentativi di kill** nello stesso turno. Parte pronta al Turno 1; se non usata resta disponibile, dopo l'uso si ricarica per 3 turni (al 3° turno successivo è di nuovo pronta). |
| `p12` | Doña Valeria de Mendoza | 31 | Madrid, Spagna | F | **Fine Gioco (35%):** può tentare di manipolare/sedurre **qualsiasi** giocatore vincitore del gioco (senza vincolo di genere). Se ha perso e riesce, scambia posto con lui ottenendo il `+1 step`; se ha già vinto e riesce, fa retrocedere quel vincitore facendo scalare la classifica (il 1° degli sconfitti ottiene il `+1 step`). |

---

## 5. Catalogo Giochi & Enigmi (Implementati in `index.html`)
- **Enigmi (55 totali — `e1`–`e55`):**
  - 5 originali (`e1`–`e5`) + 50 nuovi enigmi (`e6`–`e55`) con **normalizzazione risposte** (`normalizeAnswer`: trim, maiuscolo, rimozione accenti/diacritici, gestione zero iniziale su `e26` `"042"`), **pescaggio casuale senza ripetizioni** (`usedEnigmaIds` su Firebase + pulsante **🎲 Pesca Enigma Casuale** in Regia) e filtro/test rapido in Sandbox.
- **Giochi (13 implementati e testabili in Sandbox):**
  1. **Gioco 1 — *Il Mosaico della Tenuta*** *(logica spaziale / incastro)*: puzzle rettangolare **7×6** (42 caselle, 8 pezzi irregolari).
  2. **Gioco 2 — *Lo Scacco del Lord*** *(scacchi / tattica)*: matto forzato in 3 mosse lato Nero (`Ng3+`, `Rh1+`, `Rxf1#`).
  3. **Gioco 3 — *Il Pendolo del Salone*** *(percezione del tempo)*: 3 manche alla cieca (`5s`, `7s`, `10s`), classifica sullo scarto cumulativo.
  4. **Gioco 4 — *La Sfera del Caveau*** *(sliding puzzle)*: rompicapo a scorrimento **4×6** (*Get the Ball Out! 4*).
  5. **Gioco 5 — *Il Labirinto della Lanterna*** *(multiplayer real-time / fog of war / fisica)*: griglia dinamica in base ai giocatori vivi (`N ≤ 4` → `19×19`, `5–8` → `25×25`, `N ≥ 9` → `31×31`, salvata in `gameData/{mazeSeed, gridSize}`), Growing Tree ibrido 55% Prim / 45% DFS + 4 brecce anti-scorciatoia + piazzetta spawn `3×3`, strade larghe (`CELL_SIZE = 72 px`, `PLAYER_RADIUS = 13 px`), telecamera centrata con zoom-out fluido (`1.0 → 0.65`) senza minimappa, Fog of War con lanterna progressiva (`2.2` caselle per `15s` poi espansione fino a `90s` + aloni personali `0.8` caselle per avversari vicini), Joystick Virtuale Analogico + Frecce/WASD, fisica 60 FPS (scivolamento sui muri + spinte cerchio-cerchio anti-ostruzione), sync `gameLive` ogni `70ms` con lerp, classifica per tempo d'uscita / BFS `distToExit`, e 5 bot fisici in Sandbox.
  6. **Gioco 6 — *La Teca di Lord Montclair*** *(colpo d'occhio / memoria fotografica)*: osservazione `img/teca.jpg` (**60s**) + 10 domande lampo da `10s` (`100 pt + bonus velocità`).
  7. **Gioco 7 — *Il Telegrafo di Montclair*** (`g7`, *velocità / resistenza*): **60 secondi** per premere il tasto in ottone il maggior numero di volte possibile (**un dito alla volta** tramite Pointer Events + `isPrimary` + `activePointerId`, anti-zoom mobile, conteggio locale con invio unico `{ taps, submittedAt }` a fine tempo o chiusura anticipata Regia).
  8. **Gioco 8 — *I Corvi del Cortile*** (`g8`, *conteggio rapido*): 3 manche (`14s`, `16s`, `18s`) su Canvas notturno deterministico (`gameSeed`) con corvi bersaglio + pipistrelli e civette distrattori, risposta numerica entro `10s`, classifica per `totalError` crescente (tie-break `totalTimeMs`).
  9. **Gioco 9 — *Il Carillon di Montclair*** (`g9`, *memoria sequenziale*): griglia `3×2` di 6 campane con Web Audio opzionale, sequenza deterministica fino a 15 note in `75s`, chiusura al 1° errore, classifica per `maxLevel` decrescente (tie-break `timeMs`).
  10. **Gioco 10 — *La Serratura del Caveau*** (`g10`, *timing & precisione*): Canvas circolare con tacca dorata e lancetta rotante (`60s`, max `3` errori); ogni perno inverte rotazione, velocizza e restringe la tacca; classifica per `pinsUnlocked` decrescente (tie-break `avgErrorDeg`).
  11. **Gioco 11 — *Il Ballo in Maschera*** (`g11`, *trova l'intruso*): 8 round progressivi (`4×4` fino a `8×8`) con simboli vittoriani SVG ad alto contrasto (`+2s` penalità a errore); classifica per completamento / `totalTimeMs` crescente, poi `roundsCleared` decrescente.
  12. **Gioco 12 — *Il Duello del Salone*** (`g12`, *riflessi con finte*): 5 manche deterministiche sul candelabro con fiamme blu finta (`NON TOCCARE!`) e fiamma dorata (`ORA!`), penalità `1500 ms` su anticipi/finte, classifica per `avgReactionMs` crescente.
  13. **Gioco 13 — *Il Salone dei Fasci*** (`g13`, *sopravvivenza multiplayer real-time*): griglia `9×9` per `60s` con fasci di luce deterministici (`gameSeed`) su righe/colonne in escalation (sempre ≥ 2 righe e ≥ 2 colonne libere), posizioni live e collisioni rigide tramite `rooms/{roomCode}/gameLive`, modalità spettatore per gli eliminati, pari merito di tutti i sopravvissuti ai `60s` (anche oltre `Math.floor(N / 2)`), e 5 bot intelligenti in Sandbox.

---

## 6. Prossimi Passi (Da Progettare & Sviluppare)
- [x] **Implementazione completa su `index.html`:** Struttura/Lobby/Abilità, Libreria 55 Enigmi + `usedEnigmaIds`, Controllo Avvio Regia a 2 step (`gameStarted` / `enigmaStarted`), tutti i **13 minigiochi competitivi** (`game_1`–`game_6`, `g7`–`g13`), e l'**intera Stanza 360° — *Lo Studio di Lord Montclair* (`#view-final-room`)** in Three.js con giroscopio, drag/tastiera, **14 hotspot interattivi**, **Inventario persistente + toast**, schermate zoom verticali `9:16` con **hitbox 100% invisibili a riposo**, calibrazione coordinate live in Sandbox, **lente circolare `2.5×` riutilizzabile** e **tutto l'Enigma Finale completo dall'inizio alla fuga**:
  - *Catena 1:* `scrivania` (lettera Falkland + Lente 🔍) → `mappamondo` 3D (Piccola Chiave 🗝️) → `cassetto` 2-step (Cavallino 🐴) → `camino` (conferma fuoco + Lancetta d'ottone 🕰️).
  - *Catena 2:* `5 Ritratti` con lente `2.5×` (`III - IX - VI - IV - X`) → `libreria` (13 enciclopedie + Prisma di cristallo 💎) → `lampadario` (fascio 360°) → `quadro_paesaggio` illuminato (`17 APRILE 1740 — 15:45`).
  - *Gran Finale:* `pendolo` (inserimento Lancetta d'ottone + regolazione manuale `15:45` / `3:45` e `17 APRILE 1740` → sportello inferiore con Chiave dello Studio 🔑) → `porta_pendolo` (apertura porta & schermata di vittoria).
- [ ] **Logica Sprint Finale Multiplayer:** gestione duale finalisti/non-finalisti, penalità 1 min/step, sospensione Enigma Finale e countdown 10s ogni 2m30s.
- [ ] **Eventi Preimpostati Regia & Strumenti di Emergenza (Override).**
