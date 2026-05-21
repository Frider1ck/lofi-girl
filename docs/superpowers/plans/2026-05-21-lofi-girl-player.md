# Lofi Girl Player Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a static two-file web page that plays the Lofi Girl 24/7 live stream as a fullscreen video background, with volume control and links.

**Architecture:** Fetch the HLS stream URL from the Piped API (open-source YouTube frontend), play it with HLS.js in a native `<video>` element set to fullscreen background. If the primary Piped instance fails, try two fallbacks; if all fail, show an error overlay with a YouTube link.

**Tech Stack:** Vanilla HTML/CSS/JS, HLS.js (CDN), Piped API

---

## File Map

| File | Responsibility |
|------|---------------|
| `index.html` | Markup + all inline JS (stream loading, volume control) |
| `style.css` | Layout, fullscreen video, overlay styles, volume slider |

---

### Task 1: Project scaffold

**Files:**
- Create: `index.html`
- Create: `style.css`

- [ ] **Step 1: Init git repo**

```bash
git init
```

- [ ] **Step 2: Create index.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Lofi Girl</title>
  <link rel="stylesheet" href="style.css">
  <script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
</head>
<body>
  <p style="color:white">scaffold ok</p>
</body>
</html>
```

- [ ] **Step 3: Create style.css**

```css
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

body {
  background: #0f0f0f;
  height: 100vh;
  overflow: hidden;
}
```

- [ ] **Step 4: Verify in browser**

Open `index.html` in a browser (or run `npx serve .` / `python -m http.server`).
Expected: dark page with white "scaffold ok" text.

- [ ] **Step 5: Commit**

```bash
git add index.html style.css
git commit -m "feat: project scaffold"
```

---

### Task 2: Fullscreen layout structure

**Files:**
- Modify: `index.html`
- Modify: `style.css`

- [ ] **Step 1: Replace body content in index.html with full markup**

Replace everything inside `<body>` with:

```html
  <!-- Fullscreen video background -->
  <video id="stream" autoplay playsinline muted></video>

  <!-- Top overlay: title + live badge -->
  <div class="overlay top">
    <div class="title-block">
      <span class="title">Lofi Girl</span>
      <span class="subtitle">beats to relax / study to</span>
    </div>
    <div class="live-badge">
      <span class="live-dot"></span>
      <span>LIVE</span>
    </div>
  </div>

  <!-- Bottom overlay: volume + links -->
  <div class="overlay bottom">
    <div class="volume-control">
      <span class="volume-icon">🔊</span>
      <input type="range" id="volume" min="0" max="100" value="70">
    </div>
    <div class="links">
      <a href="https://www.youtube.com/watch?v=jfKfPfyJRdk" target="_blank" rel="noopener">▶ YouTube</a>
      <!-- Replace YOUR_GITHUB_URL and YOUR_COFFEE_URL with your actual links -->
      <a href="YOUR_GITHUB_URL" target="_blank" rel="noopener">⊙ GitHub</a>
      <a href="YOUR_COFFEE_URL" target="_blank" rel="noopener">☕ Coffee</a>
    </div>
  </div>

  <!-- Error state (hidden by default) -->
  <div id="error" class="error hidden">
    <p>Stream unavailable</p>
    <a href="https://www.youtube.com/watch?v=jfKfPfyJRdk" target="_blank" rel="noopener">Open on YouTube →</a>
  </div>
```

- [ ] **Step 2: Add layout CSS to style.css**

Append to `style.css`:

```css
#stream {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  z-index: 0;
}

.overlay {
  position: fixed;
  left: 0;
  right: 0;
  z-index: 1;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px 24px;
}

.overlay.top {
  top: 0;
}

.overlay.bottom {
  bottom: 0;
  background: linear-gradient(transparent, rgba(0, 0, 0, 0.75));
  padding-top: 48px;
}

.title-block {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.title {
  font-family: Georgia, serif;
  font-size: 13px;
  letter-spacing: 4px;
  text-transform: uppercase;
  color: #c8a87e;
}

.subtitle {
  font-family: monospace;
  font-size: 9px;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: #6a5a4a;
}

.live-badge {
  display: flex;
  align-items: center;
  gap: 6px;
  font-family: monospace;
  font-size: 9px;
  letter-spacing: 2px;
  color: rgba(200, 168, 126, 0.7);
}

.live-dot {
  width: 6px;
  height: 6px;
  background: #e05050;
  border-radius: 50%;
}
```

- [ ] **Step 3: Verify in browser**

Open `index.html`. Expected: dark page, "LOFI GIRL / beats to relax / study to" top-left, "● LIVE" top-right, bottom gradient bar with volume slider and links.

- [ ] **Step 4: Commit**

```bash
git add index.html style.css
git commit -m "feat: fullscreen layout with top/bottom overlays"
```

---

### Task 3: Volume slider styles

**Files:**
- Modify: `style.css`

- [ ] **Step 1: Append volume and links CSS to style.css**

```css
.volume-control {
  display: flex;
  align-items: center;
  gap: 10px;
  flex: 1;
  max-width: 220px;
}

.volume-icon {
  font-size: 13px;
  color: rgba(200, 168, 126, 0.8);
}

input[type="range"] {
  -webkit-appearance: none;
  appearance: none;
  flex: 1;
  height: 3px;
  background: rgba(255, 255, 255, 0.15);
  border-radius: 2px;
  outline: none;
  cursor: pointer;
}

input[type="range"]::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 10px;
  height: 10px;
  background: #c8a87e;
  border-radius: 50%;
  cursor: pointer;
  box-shadow: 0 0 6px rgba(200, 168, 126, 0.5);
}

input[type="range"]::-moz-range-thumb {
  width: 10px;
  height: 10px;
  background: #c8a87e;
  border-radius: 50%;
  cursor: pointer;
  border: none;
  box-shadow: 0 0 6px rgba(200, 168, 126, 0.5);
}

.links {
  display: flex;
  gap: 20px;
}

.links a {
  font-family: monospace;
  color: rgba(150, 120, 90, 0.8);
  font-size: 9px;
  letter-spacing: 2px;
  text-transform: uppercase;
  text-decoration: none;
  transition: color 0.2s;
}

.links a:hover {
  color: #c8a87e;
}
```

- [ ] **Step 2: Verify in browser**

Slider thumb should appear as a small warm-beige circle. Links should be muted and brighten on hover.

- [ ] **Step 3: Commit**

```bash
git add style.css
git commit -m "feat: volume slider and links styles"
```

---

### Task 4: Error state styles

**Files:**
- Modify: `style.css`

- [ ] **Step 1: Append error overlay CSS to style.css**

```css
.error {
  position: fixed;
  inset: 0;
  z-index: 2;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 16px;
  background: rgba(0, 0, 0, 0.85);
}

.error.hidden {
  display: none;
}

.error p {
  font-family: monospace;
  color: #6a5a4a;
  font-size: 11px;
  letter-spacing: 3px;
  text-transform: uppercase;
}

.error a {
  font-family: monospace;
  color: #c8a87e;
  font-size: 10px;
  letter-spacing: 2px;
  text-transform: uppercase;
  text-decoration: none;
  border: 1px solid rgba(200, 168, 126, 0.4);
  padding: 8px 20px;
  transition: background 0.2s;
}

.error a:hover {
  background: rgba(200, 168, 126, 0.1);
}
```

- [ ] **Step 2: Temporarily test error state**

In browser devtools console run:
```js
document.getElementById('error').classList.remove('hidden')
```
Expected: dark overlay with "STREAM UNAVAILABLE" text and styled "OPEN ON YOUTUBE →" button.

Then run to hide it again:
```js
document.getElementById('error').classList.add('hidden')
```

- [ ] **Step 3: Commit**

```bash
git add style.css
git commit -m "feat: error overlay styles"
```

---

### Task 5: Stream loading JS

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add script block before closing `</body>` tag in index.html**

```html
  <script>
    const PIPED_INSTANCES = [
      'https://pipedapi.kavin.rocks',
      'https://pipedapi.adminforge.de',
      'https://piped-api.garudalinux.org'
    ];
    const VIDEO_ID = 'jfKfPfyJRdk';

    function getSavedVolume() {
      const saved = localStorage.getItem('lofi-volume');
      return saved !== null ? parseFloat(saved) : 0.7;
    }

    async function fetchHlsUrl(instance) {
      const resp = await fetch(`${instance}/streams/${VIDEO_ID}`);
      if (!resp.ok) throw new Error(`HTTP ${resp.status}`);
      const data = await resp.json();
      if (!data.hls) throw new Error('no hls field');
      return data.hls;
    }

    async function loadStream() {
      const video = document.getElementById('stream');
      let hlsUrl = null;

      for (const instance of PIPED_INSTANCES) {
        try {
          hlsUrl = await fetchHlsUrl(instance);
          break;
        } catch (e) {
          console.warn(`Piped instance failed (${instance}):`, e.message);
        }
      }

      if (!hlsUrl) {
        document.getElementById('error').classList.remove('hidden');
        return;
      }

      const vol = getSavedVolume();

      if (Hls.isSupported()) {
        const hls = new Hls({ autoStartLoad: true });
        hls.loadSource(hlsUrl);
        hls.attachMedia(video);
        hls.on(Hls.Events.MANIFEST_PARSED, () => {
          video.muted = false;
          video.volume = vol;
          video.play().catch(() => {
            // Autoplay blocked — stay muted until user interacts
            video.muted = true;
            document.addEventListener('click', () => {
              video.muted = false;
              video.volume = vol;
            }, { once: true });
          });
        });
        hls.on(Hls.Events.ERROR, (_e, data) => {
          if (data.fatal) {
            document.getElementById('error').classList.remove('hidden');
          }
        });
      } else if (video.canPlayType('application/vnd.apple.mpegurl')) {
        // Safari native HLS support
        video.src = hlsUrl;
        video.addEventListener('loadedmetadata', () => {
          video.muted = false;
          video.volume = vol;
          video.play().catch(() => {});
        });
      } else {
        document.getElementById('error').classList.remove('hidden');
      }
    }

    // Volume slider wiring
    const volumeSlider = document.getElementById('volume');
    volumeSlider.value = getSavedVolume() * 100;

    volumeSlider.addEventListener('input', () => {
      const vol = volumeSlider.value / 100;
      document.getElementById('stream').volume = vol;
      localStorage.setItem('lofi-volume', vol);
    });

    loadStream();
  </script>
```

- [ ] **Step 2: Verify stream loads**

Open `index.html` via a local server (`npx serve .` or `python -m http.server 8080`). Open browser at `http://localhost:8080`.

Expected:
- Browser console shows no fatal errors
- After 5–10 seconds the Lofi Girl video appears as fullscreen background
- Audio plays (or prompts interaction if autoplay is blocked)
- Volume slider changes audio level

If Piped API is down at test time, console will show warnings for each failed instance, then the error overlay appears with the YouTube link.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: stream loading via Piped API with HLS.js and fallback chain"
```

---

### Task 6: Deploy to static host

**Files:** none (deployment config only if needed)

- [ ] **Step 1: Replace placeholder links in index.html**

In `index.html`, find:
```html
<a href="YOUR_GITHUB_URL" target="_blank" rel="noopener">⊙ GitHub</a>
<a href="YOUR_COFFEE_URL" target="_blank" rel="noopener">☕ Coffee</a>
```

Replace `YOUR_GITHUB_URL` and `YOUR_COFFEE_URL` with actual URLs.

- [ ] **Step 2: Push to GitHub**

```bash
git remote add origin https://github.com/YOUR_USERNAME/lofi-girl.git
git branch -M main
git push -u origin main
```

- [ ] **Step 3: Deploy (choose one)**

**Option A — Netlify (drag & drop):**
Go to [netlify.com/drop](https://app.netlify.com/drop), drag the project folder. Done. Get a `*.netlify.app` URL.

**Option B — Vercel:**
```bash
npx vercel --prod
```
Follow prompts. Get a `*.vercel.app` URL.

**Option C — GitHub Pages:**
In repo Settings → Pages → Source: Deploy from branch `main`, folder `/`. Get `https://YOUR_USERNAME.github.io/lofi-girl`.

- [ ] **Step 4: Verify on deployed URL**

Open the deployed URL in an incognito window.
Expected: Lofi Girl stream plays as fullscreen background, volume slider works, links open correctly.
