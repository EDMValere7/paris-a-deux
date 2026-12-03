# Paris à deux

Il viaggio a Parigi di Enrico e Nicole, 5–8 dicembre 2026. È un'app web statica: una sola pagina, nessun build e nessuna dipendenza da installare.

## Cosa c'è dentro

```
index.html               l'app (HTML, CSS e JS)
deep.js                  i racconti di approfondimento di ogni tappa
manifest.webmanifest     per aggiungerla alla schermata Home
assets/
  icon-192.png, icon-512.png, apple-touch-icon.png
  codes/                 QR e codici dei biglietti, ritagliati dai PDF originali
docs/
  louvre-biglietti.pdf
  sainte-chapelle-biglietti.pdf
```

## Pubblicarla con GitHub Pages

1. Crea un nuovo repository su GitHub e carica tutti i file di questa cartella, mantenendo le sottocartelle.
2. Vai in **Settings → Pages**.
3. In **Source** scegli **Deploy from a branch**, poi il branch `main` e la cartella `/ (root)`. Salva.
4. Dopo un minuto l'app è online su `https://<tuo-utente>.github.io/<nome-repo>/`.

## Sul telefono come un'app

- **iPhone:** apri il link in Safari, tocca Condividi e poi **Aggiungi alla schermata Home**.
- **Android:** apri il link in Chrome, poi menu ⋮ e **Aggiungi a schermata Home**.

Si apre a tutto schermo con la sua icona. Cuori e checklist restano salvati sul telefono.

## Attenzione alla privacy

Dentro ci sono i QR dei biglietti, i nomi, il codice del parcheggio e l'ID della prenotazione. Su GitHub Pages chiunque abbia il link può aprire l'app e usare quei codici.

- Il link non va condiviso.
- Al repository dai un nome poco ovvio.
- L'app ha già il tag `noindex`, così i motori di ricerca non la mostrano.
- Un repository privato con Pages richiede un piano GitHub a pagamento.
- Dopo il viaggio, cancella il repository o almeno le cartelle `docs/` e `assets/codes/`.

## Modificare il programma

Tutti i dati sono in cima allo script di `index.html`:

- `DAYS`: giornate e tappe;
- `WAL`: il Wallet con parcheggio, biglietti, cena e hotel;
- `CHECK`: la checklist;
- `FIX`: le note sulle modifiche.

I racconti di ogni tappa sono in `deep.js`, uno per chiave (`deep:'louvre'` nella tappa).

Gli orari sono in ora italiana e francese, che a dicembre coincidono (UTC+1).
