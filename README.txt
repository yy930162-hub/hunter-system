# Hunter System

A bilingual Arabic/English installable web app (PWA).

## Publish with GitHub Pages (free)
1. Create a GitHub account and a new public repository named `hunter-system`.
2. Upload **all five files** in this folder to the repository root: `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`.
3. In the repository, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for the published URL shown on the Pages screen. Open it over HTTPS on Android Chrome.
6. Use the browser menu → **Install app** or **Add to Home screen**. You can share the URL with anyone.

## Included
- First-launch Arabic/English selection and language setting.
- Hunter levels, XP, daily missions, badges and activity log.
- Home/gym beginner plan.
- Camera-based experimental pose counter for squats and push-ups.
- Arabic/English voice cues using browser speech synthesis.
- Local progress storage, backup copy, reset, share and install controls.
- Basic offline shell caching after the first successful visit.

## Important limitations
- Camera and pose analysis need HTTPS, camera permission, a supported browser and an internet connection to download MediaPipe and its model on first use.
- Pose detection is experimental and can miscount or give incorrect posture cues. It is not medical or professional coaching.
- Progress is stored in the current browser/device. It does not automatically sync between users or devices.
- This is a PWA website, not a Play Store APK. A Play Store release requires a separate Android packaging and developer-account process.
