# BumpRadar Live

Anonymous crowd-sourced pothole mapping and pothole-avoidance GPS navigation powered by **OpenStreetMap**, **OSRM**, and **Firebase Firestore**.

## Included Repository Files
- `index.html` — Complete single-page web application with live hardware GPS, accelerometer/gyroscope bump detection, OSRM road-centerline snapping, 8-meter spatial clustering, and turn-by-turn avoidance routing.
- `manifest.json` — Progressive Web App (PWA) manifest for full-screen installation on Android and iOS home screens.
- `firestore.rules` — Reference copy of the active Firestore security rules for `bumpradar-live`.
- `.nojekyll` — Ensures GitHub Pages serves static files directly without Jekyll processing.

## GitHub Pages Deployment
1. Upload all extracted files (`index.html`, `manifest.json`, `firestore.rules`, `README.md`, and `.nojekyll`) to the root of your GitHub repository.
2. Open the repository **Settings > Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
4. Open your live `https://<username>.github.io/<repo-name>/` URL over HTTPS on your mobile device.
