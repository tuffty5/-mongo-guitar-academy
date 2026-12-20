# Mongo Guitar Academy

A beginner-friendly, installable Progressive Web App (PWA) for acoustic guitar.

## Included
- Six guided beginner lessons
- G, C, D, Em and Am chord diagrams
- Browser-based chromatic tuner using the microphone
- Practice timer, checklist and local progress tracking
- Offline caching after the first successful load

## Publish it for iPhone installation
A PWA needs to be served from HTTPS (or localhost for development).

### GitHub Pages
1. Create or sign in to a GitHub account.
2. Create a public repository named `mongo-guitar-academy`.
3. Upload all files and folders from this package (keep `index.html` at the repository root).
4. In the repository, open **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. Open the published HTTPS address on your iPhone.

### Add to Home Screen
- Safari: open the published site → Share → Add to Home Screen → Add.
- Chrome on iPhone: open the site → Share menu → Add to Home Screen (if shown). If unavailable, use Safari.

The microphone tuner requires HTTPS and microphone permission. On iPhone, grant microphone access when prompted. If the tuner is not available in a particular browser, use a dedicated tuner app.

## Privacy
Lesson completion and practice minutes are stored in the browser's local storage on this device. The tuner processes microphone audio in the browser and does not upload audio. No analytics or account service is included.

## Notes
This is a web app/PWA package, not a signed native iOS `.ipa` or an App Store submission. The project must be hosted over HTTPS before the PWA can be installed and its service worker/offline cache activated.


## Deployment

GitHub Pages is deployed automatically from the `main` branch using the workflow in `.github/workflows/pages.yml`. The workflow enables Pages and publishes the repository root whenever website files are updated.
