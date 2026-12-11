# Silver Vault — version 0.4

## What's included
- Android-friendly installable PWA
- PIN gate and AES-GCM encrypted local archive
- Purchase records with quantity, grams, purity, date, seller, total paid, spot-at-purchase and notes
- Automatic fine-silver weight, cost per fine ounce and premium calculations
- Home summary: fine silver ounces/grams, weighted average cost/oz, invested amount, estimated melt value and unrealised gain/loss
- Live XAG/EUR spot quote from Gold API, cached locally
- Historical silver chart with 1D, 1W, 1M, 3M, 6M, 1Y, 2Y, 5Y and ALL ranges
- Automatic purchase spot fill: live quote for today; nearest available historical close for past dates
- Historical EUR chart data cached locally for 24 hours; live spot requests are throttled locally to at most one per minute
- Encrypted manual backup export and restore

## Market data and limits

**Live price:** `https://api.gold-api.com/price/XAG/EUR`. Gold API says its real-time `/price` endpoint is free and does not require an API key. The provider updates prices about every 30 seconds and documents a limit of 6 requests per second. Silver Vault is much gentler: it caches the last quote and makes no more than one live request per minute from this app unless the user explicitly taps Refresh.

**Historical silver chart and past purchase dates:** `https://www.gold.de/api/index.php?cur=e&em=s&zr=10j&stkl=oz&from=&to=&func=emk`. Gold.de publishes daily silver reference prices directly in EUR per troy ounce, with up to roughly ten years of history. Silver Vault stores this history locally for 24 hours and filters it for the selected chart range. No currency conversion is applied. This is a daily reference series, not intraday ticks or necessarily the exact LBMA benchmark; the public chart feed could change without notice. The 1D and 1W views use local spot snapshots saved while the app is open, when enough snapshots exist. Past purchase dates use the nearest preceding available daily EUR reference price.
Gold API live spot prices are per troy ounce. Silver Vault never sends collection contents, purchase dates, quantities, dealers, notes, PINs or backups to either market-data provider.

## Privacy
The collection, local market cache and purchase records are stored in this browser's localStorage as AES-GCM ciphertext. Your PIN is never transmitted. The only external requests are public market-price requests; they contain no collection information. The service worker caches only the app shell, not price API responses.

The PIN is a local access barrier and encryption key, not protection against a compromised/rooted phone or someone inspecting the browser while unlocked. Keep your phone locked and exported backups secure. If you forget your PIN, the encrypted vault cannot be recovered.

## Install on Android (PWA)
A PWA must be served from HTTPS. The easiest route is to host these static files on a HTTPS static host. You do not need a database or backend; the app's archive stays on your phone.

### GitHub Pages option
1. Create a GitHub account if you don't already have one.
2. Create a new repository, for example `silver-vault-app`.
3. Upload the contents of the `silver-vault` folder (`index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`) to the repository root.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. It will give you an HTTPS address similar to `https://YOUR-USERNAME.github.io/silver-vault-app/`.
7. Open that address in Chrome on your Android phone.
8. Tap Chrome's three-dot menu → **Install app** (or **Add to Home screen**, depending on Chrome version).
9. Launch Silver Vault from the new home-screen icon.

The app code is hosted by GitHub Pages, but your PIN and collection are not uploaded to GitHub. Do not put personal purchase records into the repository. You can also use another HTTPS static host you trust.

## Important
- If you clear Chrome site data, uninstall/clear the app's storage, or change browser profiles/origins, the local archive may be lost. Export encrypted backups regularly.
- If you forget your PIN, the vault cannot be decrypted.
- This is a PWA, not a Play Store APK.


## Version 0.6
- Steel collector-style collection grid with optional coin photos.
- Coin photos are resized on-device and stored inside the encrypted local vault.
- Coin detail view includes a subtle animated foil shimmer and pointer-based 3D tilt.
- Removed promotional/slogan copy from the interface.


## Version 0.7
- Collection is now a three-column grid on phone screens as well as larger displays.
- Coin detail has an explicit **Enable phone tilt** control using the device gyroscope/orientation sensor where supported.
- iOS-style browsers that require sensor permission request it after the user taps the control; Android Chrome normally enables the sensor after the tap if the browser/device allows it.
- Pointer tilt remains available before phone tilt is enabled.
- Enhanced the animated foil sheen with an additional moving highlight.


## Version 0.8
- Added optional Numista catalogue number field to new purchase records.
- Recognises the two Numista entries already identified: N#162076 (2019 Tuvalu Captain America) and N#370269 (2023 Charles III Coronation £2).
- Coin detail supports separate obverse and reverse images; tap the coin to flip between the two sides.
- Collection thumbnails use the obverse image and remain static.
- Existing single-photo records remain compatible.
- Coin photos are compressed and stored in the encrypted local vault.


## Version 0.9 — first hosted installation
- Service worker now checks the network for the app document and falls back to the cached copy offline.
- Old Silver Vault shell caches are removed when the new service worker activates.
- New service worker calls skipWaiting and claims open clients so app-shell updates can activate promptly.
- Manifest theme/background colours match the steel interface.
- Host the contents of this folder at one stable HTTPS URL; do not launch index.html from the phone's Downloads folder.
