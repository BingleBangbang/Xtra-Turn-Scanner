# Xtra Turn — MTG Stock Scanner (first version)

A mobile-first, local-first Progressive Web App prototype for iPhone. It stores stock in the browser's `localStorage`; no account or backend is required.

## Included
- Camera capture and photo upload.
- In-browser OCR (Tesseract.js) to suggest a card name.
- Scryfall catalogue lookup for exact printings, set, collector number and card image.
- Manual finish selection after importing; edit foil/non-foil/etched at any time.
- Duplicate scans increase quantity for the same printing and finish.
- Search, sorting, finish filtering, stock value, edit/delete.
- CSV export with card name, set, card number, finish, quantity, GBP price, Cardmarket link and stock value.

## Important pricing limitation
This first version does **not** fetch live Cardmarket UK-seller listings. Scryfall's EUR/USD reference prices may be converted approximately to GBP and are clearly labelled as a reference only. If no reference exists, the card is added at £0. The user can enter a manual GBP price. Never treat these as verified UK-lowest prices.

## Run / install on iPhone
A PWA must be served over HTTPS (or localhost). Easiest:
1. Upload the contents of this folder to a static host that provides HTTPS (for example GitHub Pages or Netlify).
2. Open the HTTPS site in Safari on iPhone.
3. Use Share → Add to Home Screen.
4. Allow camera access when prompted.

For local testing on a computer, run a static server in this folder, e.g. `python -m http.server 8000`, then open `http://localhost:8000`.

## Data and backup
Data is stored only in this browser on this device. Clearing Safari website data can erase it. Export CSV regularly. The app currently does not sync between devices and does not have an import/restore workflow.

## Next development steps
- Add CSV import/restore and a backup reminder.
- Verify Scryfall printing matching with real card samples; OCR is best-effort.
- Add a UK-only Cardmarket price provider only if an authorised and reliable listing-data source is available.
- Add game adapters for Pokémon, One Piece and other TCGs without changing the stock model.
- Consider IndexedDB instead of localStorage before large-scale batch scanning.
