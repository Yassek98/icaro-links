# ICARO · Link Hub & Merch e Artisti

Pagina pubblica di destinazione del QR code ufficiale di **ICARO** (`@icaro_group`):

- **Hub principale:** `https://yassek98.github.io/icaro-links/`
- **Sezione Merch e Artisti:** `https://yassek98.github.io/icaro-links/merch/`

## Struttura

- `index.html` + `links.json` — Hub principale (1. Instagram, 2. Open Call, 3. Satispay, 4. Merch e Artisti).
- `merch/index.html` — Catalogo interattivo Merch + Directory Artisti, con deep link per opera (`merch/#01-mano-tesa`) e per artista (`merch/#artista/archiviosava`).
- `data/artists.json` — Anagrafica pubblica degli artisti (1 record per persona: nome, `@handle`, ruoli, bio breve, link esterni).
- `data/merch.json` — Catalogo poster/merch (codice `#01`..., titolo, evento, immagine `.webp`, link post IG, crediti multi-ruolo collegati via `artist_id`).
- `assets/posters/` — Anteprime `.webp` ottimizzate per mobile (`840×1188 px`, ~80–190 KB ciascuna).

## Come aggiornare senza cambiare il QR code

1. **Link principali:** modifica `links.json` (aggiungi, riordina o imposta `"active": false`).
2. **Nuovo artista:** aggiungi un oggetto in `data/artists.json` (con `id` univoco).
3. **Nuovo poster o merch:** aggiungi la cover `.webp` leggera in `assets/posters/` e un oggetto in `data/merch.json` collegando gli autori tramite `artist_id`.
4. **Pubblica:** commit + push su `main`. GitHub Pages aggiorna il sito automaticamente in pochi secondi.

Icone supportate in `links.json`: `instagram`, `sparkles`, `heart`, `gallery`, `calendar`, `ticket`, `link`.

> Questo repository contiene esclusivamente file pubblici e immagini web ottimizzate. L'archivio privato del brand, i PDF di stampa A3, i PSD e i generatori risiedono nei repository privati `Yassek98/Icaro` e `Yassek98/Artsy`.
