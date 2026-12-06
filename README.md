# Order Diary Pro

An offline-first order and product manager based on the supplied `Order Diary.html` application.

## Project contents
- `app/src/main/assets/index.html` — redesigned responsive app, stored locally in WebView.
- `app/src/main/java/com/orderdiary/pro/MainActivity.java` — Android WebView host, gallery file chooser, back handling.
- Gradle Android Studio project files.

## Existing-data migration and safety
The original app used `localStorage` key `order-notepad-v3` with `prods`, `days`, and optional `theme`. On first launch, Order Diary Pro reads and normalizes those exact fields, retains the legacy key untouched, and saves the migrated data under `order-diary-pro-v1`. Existing order line IDs, product IDs, names, quantities, saved unit prices, date keys, and daily notes are retained. No existing values are intentionally rewritten beyond filling missing optional arrays/settings. Export a JSON backup from Settings before switching devices or restoring.

The original database did not include expense history, product purchase cost, stock, SKU, or historical cost snapshots. Those are new optional fields. Profit is therefore labelled estimated and uses current product cost for all existing sales; it does not invent historic costs, fees, tax, shipping, returns, or marketplace deductions.

## Open and build APK
1. Install Android Studio (free) and a compatible JDK (Android Studio's bundled JDK is suitable).
2. Open this `order_diary_pro` folder in Android Studio.
3. Allow Gradle sync and install Android SDK Platform 35 if prompted.
4. For a debug APK: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Android Studio shows the generated APK location (normally `app/build/outputs/apk/debug/app-debug.apk`).
6. For a signed release: **Build → Generate Signed Bundle / APK… → APK**, create or select a keystore, and follow the wizard. Keep the keystore and password safe.

No internet permission, backend, account, or remote API is used by the app. Gradle needs internet once to download Android build dependencies; the installed app's core functions are offline.

## Use
- Orders: add/edit/delete line items, search, filter by date.
- Products: selling price, purchase cost, stock and SKU.
- Reports: monthly sales, estimated product cost, entered expenses and estimated profit.
- Calendar: tap a date to see its orders.
- Notes: save notes against dates.
- Settings: six themes, accent colour, wallpaper from gallery, JSON backup/restore, CSV export.

## Wallpaper storage
Choose a photo under 5 MB. It is resized to a maximum 1600 px edge and JPEG-compressed before being stored as a data URL in local storage, so it remains offline. Device storage quotas vary; export backups regularly. Blur, brightness and overlay are applied to the wallpaper layer. Wallpaper scope can be set to dashboard or entire app. Android backup/CSV export opens the Android system Save As picker; wallpaper selection uses the system document/gallery picker.

## Testing performed / limits
- Source-level checks: HTML/JS syntax (`node --check`) and Android project structure. The HTML/JS was syntax-checked, but full interactive browser automation was not available in this environment.
- This environment does not include a full Android SDK/Gradle build chain or a physical Android device, so APK compilation, Android gallery picker behaviour, device storage persistence, and on-device offline testing have **not** been verified here. Build and test on Android Studio/device before production use.
- Browser localStorage data is origin-specific. The migration can read `order-notepad-v3` when the legacy HTML and upgraded app run in the same WebView/browser origin. If the old records are in a different browser profile/origin, open the old app and copy its JSON backup, then restore it in Order Diary Pro. Do not clear browser/app data until a backup is confirmed.
