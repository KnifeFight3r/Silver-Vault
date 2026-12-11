# Silver Stack

Silver Stack is a private silver-collection tracker. Use it to record the coins and bars you own, follow the silver price in euros, and see what your collection is worth.

It is designed for Android and can be installed from your browser as an app. Your collection is stored on your device, not in a Silver Stack online account.

## Open Silver Stack

Open the app:

https://knifefight3r.github.io/Silver-Vault/

In Android Chrome, open the browser menu and choose **Install app** or **Add to Home screen**. The wording depends on your browser. Then open Silver Stack from the new home-screen icon.

## First use

1. The first time you open it, create a PIN with 4–8 digits.
2. Enter the PIN again to confirm it.
3. Keep the PIN somewhere safe. It is needed to unlock and decrypt your vault.

If you forget your PIN, there is no password reset. Your encrypted collection cannot be recovered without it.

## Using the app

### Overview

The Overview screen shows:

- The latest silver spot price in euros per troy ounce.
- Your total fine-silver weight.
- Your average purchase cost per fine ounce.
- How much you have recorded as spending.
- An estimated melt value and gain or loss based on the latest spot price.
- A historical silver-price chart. Choose a time range above the chart.

Tap **Refresh market data** to request a new live quote. The app also checks for an updated quote automatically, while limiting how often it makes requests.

### Add a coin or bar

1. Open **Collection**.
2. Tap **＋ Add**.
3. Enter the coin or bar name, purchase date, quantity, weight, purity and total amount paid. These are the main details used for the calculations.
4. Seller, coin photo, Numista catalogue number, spot price and notes are optional.
5. Check the calculated figures and tap **Save to vault**.

Weight means the gross weight of each coin or bar in grams. Purity is entered as a decimal: for example, use `0.999` for 99.9% silver. Quantity is the number of identical pieces, and **Total paid** is the amount paid for the whole purchase.

For today's purchases, the spot field can use the current quote. For past dates, Silver Stack can fill it using the nearest available preceding daily historical EUR price. You can edit the value yourself. Historical prices are reference prices, not necessarily the exact price you paid.

### Collection

Your saved purchases appear as cards in the Collection screen. Tap a card to see its details, add or change its obverse and reverse photos, and view its purchase calculations. If both sides have photos, tap the coin image to flip between them.

On supported phones, use **Enable phone tilt** on the detail view to make the coin respond to the phone's motion. Browser and device sensor support can vary.

### Vault and backups

Open **Vault** from the bottom navigation to:

- Change your PIN.
- Export an encrypted backup.
- Restore a backup.
- Erase the vault from this browser.

Export a backup regularly and keep it somewhere safe. To restore it, choose **Import backup** and enter the PIN that was used when the backup was created. Restoring replaces the current vault, so make a backup of your current data first if you need to keep it.

**Erasing the vault is permanent.** Export a backup first if you want to keep your records.

## Privacy and storage

- Your PIN and collection are not uploaded to GitHub.
- Purchase records, coin photos and saved market data are stored in the browser on your device, encrypted using AES-GCM.
- The PIN is used to derive the encryption key. Silver Stack does not have a PIN reset service.
- The app contacts public market-data services to retrieve silver prices. These requests do not include your collection, purchases, PIN or notes.
- The app does not use an online collection account or cloud database.

The app itself is hosted on GitHub Pages. The source code in this repository is public; your personal vault data is not stored in the repository.

**Important:** Clearing the browser's site data, clearing the app's storage, changing browser profiles, or moving to a different browser or app address can make your local vault unavailable. Keep encrypted backups. The PIN and encryption do not protect data on a compromised device or while the vault is unlocked.

## Silver-price sources

- **Live quote:** Gold API, XAG/EUR, in euros per troy ounce.
- **Historical prices:** Gold.de daily silver reference prices, quoted directly in euros per troy ounce.

Historical chart data is daily reference data, not a stream of intraday prices. The 1-day and 1-week views use recent price snapshots saved while the app is open, when enough snapshots are available. Market feeds can be unavailable or change, so the app may show its last saved quote or cached history.

Silver Stack is a personal tracking tool. Its melt value and gain/loss figures are estimates based on recorded purchases and public spot prices; they do not include dealer premiums, selling fees, taxes or other costs unless you account for them yourself.

## About the app

Silver Stack is a browser-based Progressive Web App (PWA), not a Play Store app. It needs an internet connection to fetch current market prices and receive app updates, but your saved collection can be viewed offline after it has loaded on your device.
