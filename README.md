# REDLINE v1.2.3

Standalone Hot Wheels collection manager adapted from RELIC. Manual catalogue, garage, series grouping, HUF prices, photos and JSON backups. Data stays in browser local storage. No external catalogue or account required. Enable GitHub Pages from main / root to host. PWA uses a service worker for offline access.

## Photo scanner
Open Add car, choose a packaging photo, and tap Scan photo. Tesseract.js runs OCR in the browser; internet access is required to load the engine and language data. Suggested fields must be reviewed. Loose cars are not visually identified. No paid API required.

Scanner supports Silver Series, Fast & Furious, Graphic Remix, series numbers and a second OCR pass on the bottom label.

OCR now scans five regions using sparse and block text modes, with contrast enhancement and detailed errors.

Wishlist removed; previous wishlist entries appear as Missing.
