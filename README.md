# Field Monitor - IP Webcam Viewer

A single-file web app for viewing your Android **IP Webcam** stream in the browser. No build step, no framework, no backend - it's one `index.html` you can open locally or deploy to Vercel as-is.

## How it works (and why it stays private)

This is a **static page**. Once your browser loads it, all the code runs on *your* device. The video/audio requests go straight from your browser to your phone's IP address over your local Wi-Fi - Vercel never sees the stream, and nothing is relayed or tunneled anywhere. If you're not on the same network as the phone, it simply won't connect.

## One-time setup on the phone

1. Open **IP Webcam** → scroll down → **Start server**.
2. The app shows a URL like `http://192.168.1.42:8080` - that IP is what you'll type into the web app.
3. For quality, set **Video preferences** → resolution/quality before starting (the web app can only display what the phone sends, it can't upscale or clean it up).

## Using the app

1. Open the deployed page (or `index.html` locally).
2. Type the phone's IP (port defaults to `8080`, the IP Webcam classic default).
3. Hit **Connect**. It's saved automatically for next time.
4. **Scan LAN** is a best-effort helper - it probes `.1`–`.254` on the subnet of whatever IP you last typed (or `192.168.1.x` if empty) looking for a responding camera. It's not instant and isn't guaranteed to find it (browsers can't do real network discovery), so typing the IP once is the reliable path.

## The one gotcha: HTTPS vs HTTP

If you deploy this to Vercel, the page itself loads over **HTTPS**, but IP Webcam serves the stream over plain **HTTP** on your LAN. Browsers block "insecure" content on a secure page by default. The app detects this and shows a banner - the fix is one-time per browser:

- **Chrome/Edge:** click the padlock/site info icon in the address bar → *Site settings* → set **Insecure content** to *Allow* → reload the page.
- **Firefox:** click the shield/lock icon → disable protection for this site, or use the padlock → *Connection secure* → permissions.
- **Safari (iOS/macOS):** Safari is stricter about this and may not allow it at all. If you're mainly using an iPhone/iPad or Mac, Chrome is the more reliable choice for this setup.

Alternative if you'd rather skip that step entirely: run the page locally (open `index.html` directly, or serve it over `http://` from a machine on the same LAN, e.g. `npx serve`) instead of via Vercel's HTTPS. You lose "access it from any device instantly" but avoid the mixed-content prompt.

## Deploying to Vercel

No configuration needed:

1. Push this folder (just `index.html`) to a GitHub repo, or run `vercel` from this folder with the Vercel CLI.
2. Vercel auto-detects it as a static site - no build command required.
3. Done. Open the deployed URL from any device on the same Wi-Fi as the phone.

## Features

- Auto-reconnect using the last IP you entered (saved in the browser only, never sent anywhere)
- Best-effort local network scan
- Digital zoom (buttons, scroll wheel, or drag-to-pan when zoomed) - works regardless of whether your camera app exposes a native zoom API
- Snapshot download (`.jpg`)
- Mic audio toggle, off/muted by default
- Fullscreen mode
- Live connection status with auto-retry if the stream drops

## Ideas for later

- PWA manifest so it can be "installed" to a phone's home screen
- Multi-camera grid if you add more phones
- Local (in-browser) recording of the stream to a file, via `MediaRecorder` on a canvas - still nothing leaves the device
- Battery/motion sensor readout (IP Webcam exposes some sensor data at `/sensors.json` on newer versions)
