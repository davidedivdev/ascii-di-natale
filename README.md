# ASCII di Natale

Un biglietto di Natale animato fatto di caratteri, tutto in un'unica pagina `index.html`.

- **Albero 3D** che ruota, con palline, festoni, lucine, stella e regali
- **Palla di neve 3D** con casetta, pupazzo, abete e neve che turbina (toccala per scuoterla)
- **Stelle di Natale 3D**, un mazzo di fiori con foglie, rametti di pino e bacche
- **Foto e video in ASCII**: carichi una foto o un video (verticale o orizzontale) e diventa fatto di caratteri; puoi scaricare il risultato come immagine PNG o come video MP4
- **Letterina**: tocca la busta in alto a destra per scrivere un messaggio
- Tocca la scritta "BUON NATALE" per i coriandoli
- **Musica**: un carillon suonato dal browser con melodie tradizionali di pubblico dominio (Jingle Bells, We Wish You a Merry Christmas, Deck the Halls), nessun file audio

## Pubblicarlo

È un sito statico: basta servire `index.html`.

- **GitHub Pages**: Settings → Pages → Deploy from a branch → `main` / root
- **Netlify**: trascina la cartella su app.netlify.com/drop
- **Cloudflare Pages**: crea un progetto con caricamento diretto della cartella

## Link personalizzati

- `?per=Giulia` mostra la dedica "per Giulia"
- Il pulsante "Copia link con la lettera" (visibile quando la pagina è sul tuo sito) crea un link che contiene già la letterina
- `#albero`, `#palla`, `#fiori`, `#foto` aprono direttamente una scena

## Sicurezza

Il sito è statico e non ha server. I testi che arrivano dal link (`?per=`, `?l=`) vengono solo disegnati sul canvas o inseriti con `textContent`, mai interpretati come HTML o codice, quindi non possono eseguire script.
