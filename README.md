# Canti intorno al tavolo

Accordi e testi dei canti che cantiamo a tavola, in una sola pagina da aprire sul telefono o stampare (2 colonne, 3 fogli A4).

**Apri:** https://balticinum.github.io/canti-intorno-al-tavolo/ — il pulsante in alto a destra mostra il QR code per aprirla su un altro telefono.

1. Ed ho girato
2. La Teresina
3. Se Chanto
4. La lega — solo testo, gli accordi mancano
5. La Bergera
6. Maggio di Casal Cermelli
7. Il valzer del disertore (Fuoco e mitragliatrici)

## Da dove vengono

- Testi: dal file del coro «Canti attorno al tavolo – testi» e dai testi del coro nel Drive. Sono canti tradizionali.
- Accordi: ricavati dagli spartiti del coro; il Valzer del disertore (testo e accordi) dallo spartito BalTicinum.

## Come si modifica

Tutto è nell'array `songs` dentro `index.html`:

- una casella = una battuta; `""` = l'accordo prosegue; `"F G"` = due accordi nella stessa battuta (si dividono la casella); `null` = niente battuta;
- una riga `{c:[...], v:[3,"1."]}` mette la prima/seconda volta dalla casella 3;
- nel testo le strofe sono separate da una riga vuota; una strofa che comincia con `> ` è il ritornello.

## Icona

L'icona dell'app (quando la aggiungi alla schermata Home) è il logo Balticinum con sopra il timbro giallo «CANTI»: `icone/sorgente.html` è il disegno, da cui escono i PNG in `icone/`.
