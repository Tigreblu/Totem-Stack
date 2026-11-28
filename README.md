# Totem Stack 🎮

Gioco hyper-casual creato per diventare virale su TikTok, Instagram Reels, YouTube Shorts e WhatsApp.

## 🎯 Come si gioca
1. Tocca lo schermo per far cadere il blocco colorato.
2. Il blocco si muove da solo a destra e sinistra.
3. Se atterra sul blocco sottostante, si impila e fai punti.
4. Se sbagli, perdi una vita. Hai 3 vite e 60 secondi.
5. Alla fine condividi il tuo punteggio e sfida gli amici a batterlo.

## 📱 Caratteristiche
- Partite veloci (60 secondi)
- Formato verticale per telefono (9:16)
- Nessuna installazione: si apre nel browser con un link
- Grafica e suoni generati dal codice (non servono immagini esterne)
- Pulsante "Condividi risultato" per WhatsApp, Instagram, ecc.

## 🚀 Come pubblicarlo gratis e ottenere il link

### Opzione A: GitHub Pages (link permanente, consigliato)
1. Vai su [github.com](https://github.com) e crea un repository pubblico chiamato `totem-stack`.
2. Carica il file `index.html` (Add file → Upload files).
3. Vai in **Settings → Pages**.
4. In "Branch" seleziona `main` e salva.
5. Dopo 1-2 minuti avrai un link tipo: `https://tuonome.github.io/totem-stack/`

### Opzione B: Netlify Drop (istantaneo, senza repository)
1. Vai su [netlify.com](https://www.netlify.com).
2. Trascina la cartella `TOTEM_STACK` nell'area di upload.
3. Ottieni subito un link da condividere.

## 📢 Cosa pubblicare sui social
Metti il link nella **bio di TikTok e Instagram**.

Idee per i video:
- Tu che giochi: "Chi arriva a 500 punti? Link in bio"
- Tu che sbagli: "Non ci riesco, aiutami! Qual è il vostro record?"
- Schermata del punteggio finale: "Il mio record: X punti. Batte questo?"
- Repost dei video di chi ci gioca e ti tagga

Hashtag consigliati: `#gioco` `#challenge` `#totemstack` `#gaming` `#battitorecord`

## 🛠️ Modificare il gioco
Apri `index.html` con un editor di testo (Blocco note, TextEdit, VS Code).
- Cambia i colori nella variabile `colors`
- Cambia il tempo (`let timeLeft = 60`)
- Cambia le vite (`let lives = 3`)
- Cambia il nome in tutte le parti dove compare "Totem Stack"

## 📁 File inclusi
- `index.html` — Il gioco completo (tutto in un unico file)
- `README.md` — Questo file

Buon divertimento e buona fortuna per il lancio! 🚀