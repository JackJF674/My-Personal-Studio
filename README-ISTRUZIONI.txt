MY PERSONAL STUDIO / BOOKIE - PACCHETTO PWA

CONTENUTO
- index.html: la tua app HTML, con manifest e registrazione del service worker aggiunti.
- manifest.json: nome, icona e impostazioni di installazione.
- service-worker.js: memorizza la struttura base dell'app per rendere possibile il riavvio e la schermata di fallback.
- icons/: icone 192x192 e 512x512.

PUBBLICAZIONE SU GITHUB PAGES
1. Apri il repository bookie-app.
2. Carica TUTTI i contenuti di questa cartella nella cartella principale del repository (non caricare la cartella bookie-pwa come sottocartella).
3. Verifica che index.html, manifest.json e service-worker.js siano visibili nella pagina principale del repository.
4. In Settings > Pages, scegli Deploy from a branch, branch main e folder /(root), poi Save.
5. Attendi che GitHub mostri l'indirizzo pubblico del sito.

INSTALLAZIONE
- Apri l'indirizzo HTTPS su Chrome Android.
- Apri il menu ⋮ e scegli "Installa app" oppure "Aggiungi a schermata Home".

NOTE IMPORTANTI
- Non è necessario creare un APK.
- L'app continua a usare Supabase e la funzione Edge "bookie". Le funzioni online e l'assistente AI richiedono Internet.
- Il service worker memorizza solo i file statici della shell; non memorizza richieste API, sessioni o dati personali.
- Il file contiene l'URL Supabase e una chiave publishable, concepita per l'uso nel client. Prima di rendere pubblico il repository, verifica che le tabelle Supabase abbiano RLS attivo e policy corrette e che nessuna chiave segreta/server-side sia inserita nell'HTML. Le chiavi segrete devono restare nei secrets di Supabase Edge Functions.
- Le librerie Tailwind, Supabase, Tesseract e Lucide sono caricate da CDN: per il funzionamento completo serve una connessione Internet.
