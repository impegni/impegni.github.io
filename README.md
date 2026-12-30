# Impegni

Calendario, cose da fare, obiettivi, wishlist e posti dove mangiare, in una sola app da mettere sulla schermata Home.

Sito: https://impegni.github.io

## Come funziona

- È un sito statico (`index.html`) pubblicato con GitHub Pages.
- I dati stanno nel database Firebase (Firestore) del progetto `impegni-56075`. Se `FIREBASE_CONFIG` in `index.html` vale `null`, il sito gira in **modalità prova** e i dati restano solo sul dispositivo.
- Al primo accesso si scrive il proprio nome, si sceglie la palette di colori e si crea un PIN di 6 cifre. Il dispositivo poi resta collegato.
- Le regole del database sono in `firestore.rules` e vanno pubblicate dalla console di Firebase.
