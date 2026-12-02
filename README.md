# New Icon · Programmazione social

App per tenere sotto controllo i post LinkedIn e Instagram di New Icon: calendario, uscite programmate, martedì scoperti e prodotti in archivio a cui mancano informazioni o foto.

- **Pagina:** https://newicon22.github.io/social/
- **Dati:** tutto sta in `data.json`. `index.html` legge il file a ogni apertura, quindi per aggiornare l'app basta modificare `data.json`.

## Regole del file `data.json`
- `uscite`: una riga per ogni contenuto (`tipo`: `post` o `reel`; `stato`: `programmato` o `pubblicato`). Un'uscita `programmato` con data e ora già passate viene mostrata come pubblicata.
- `archivio`: una riga per ogni cartella di "archivio linkedin new icon". `stato`: `info` (note.txt da compilare), `foto` (da rifotografare), `pronto` (pronto da preparare), `programmato`, `pubblicato`. In `manca` va la descrizione breve.
- `aggiornato`: data e ora dell'ultimo aggiornamento.

**La pagina è pubblica:** nei nomi dei prodotti niente clienti e marchi (es. "Ombrello per evento moda", non il nome della maison).

L'aggiornamento lo fa Claude a ogni programmazione (attività del lunedì) e a ogni cambio nell'archivio.
