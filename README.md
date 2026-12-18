# CLASS VISION PRO

Installable phone web app (PWA) with camera passthrough, device-orientation view tracking, MediaPipe hand tracking, draggable floating panels, YouTube, Instagram shortcut, a general browser panel, and a NetMirror-labelled browser shortcut.

## Run and install on Android
1. Publish the contents of this folder to a GitHub repository (the files must be in the repository root).
2. In **Settings → Pages**, deploy from the `main` branch and `/ (root)`.
3. Open the published HTTPS URL in Chrome.
4. Allow camera and motion permissions, then tap **Start CLASS VISION PRO**.
5. Install it using the **Install app** button if Chrome offers it, or Chrome menu → **Install app / Add to Home screen**.

## Important limitations
- This is an installable PWA, not a native APK. It uses the browser's camera and motion APIs.
- It uses phone orientation (3DoF-style view direction), not ARCore 6DoF positional tracking. Panels can remain at virtual directions while turning, but they do not track your physical walking position in the room.
- Hand tracking, Three.js, weather, video embeds, and some app content load from online services, so a network connection is required for full functionality. The service worker caches the local app shell only.
- YouTube/Instagram/streaming sites may block embedded playback or require opening in the browser. NetMirror is only a browser shortcut; no streaming content is bundled.
- Performance depends on the phone, browser, lighting, and temperature. This build has not been benchmarked on every Redmi Note 13 variant.

## Browser requirements
Use a current Chromium-based browser over HTTPS. Camera access will not work from an ordinary insecure HTTP page.
