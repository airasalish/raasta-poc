# Raasta: HTML5, CSS3 and JavaScript solution details

**Live app:** https://raasta-poc.vercel.app
**Code:** [`aira/app`](app)
**Result:** 3rd place, Citi India Hackathon 2026 (team of 5)
**My role:** Aira Salish, team lead. Product, UI/UX and app engineering.

## What it solves

Rural students often have real skills, such as stitching or repairing phones, but nobody tells them where those skills lead. Most career tools are English forms. With Raasta, a student talks in Tamil, English, Hindi or Malayalam and gets career routes, scholarship checks, a week-by-week plan and a summary for their family.

![Opportunity Radar with a match, Parent Mode, and Opportunity Radar asking for missing answers](screenshots/app-mobile-screens.png)

*Left to right: scholarship rules checked one by one, the family summary, and the same rules when some answers are missing. Unknown answers show as "?", never as a failure.*

## How it is built

Plain HTML5, CSS3 and JavaScript, with no framework and no build step. It is aimed at low-cost phones and slow networks, so there is no framework code to download.

```mermaid
flowchart LR
  A[Student speaks] --> B[voice.js<br/>records until silence]
  B --> C[Serverless API<br/>Sarvam AI]
  C --> D[app.js<br/>profile and skills]
  D --> E[engine.js<br/>rules run on the phone]
  E --> F[Routes, Radar, Path, Parent]
  D -. saved .-> G[localStorage]
  H[sw.js<br/>offline cache] -.-> F
```

### HTML5

| What I used | Why | Where |
|---|---|---|
| MediaRecorder and `getUserMedia` | Record the student's voice in the browser | [`voice.js`](app/voice.js) |
| Web Audio `AnalyserNode` | Stop recording after about 1.2 s of silence, so nobody has to press a button twice | [`voice.js`](app/voice.js) |
| Canvas 2D | Animated voice orb with idle, listening, thinking and speaking states | [`voice-orb.js`](app/voice-orb.js) |
| Service worker, Cache API, web manifest | Installable app that opens without internet after the first visit | [`sw.js`](app/sw.js), [`manifest.json`](app/manifest.json) |
| `localStorage` | Separate saved progress for each student on a shared school phone | [`auth.js`](app/auth.js) |
| Web Crypto | Sign-in PINs stored as salted SHA-256 hashes | [`auth.js`](app/auth.js) |
| History API | The phone's Back button moves between screens | [`app.js`](app/app.js) |
| ARIA roles and live regions | Screen reader support | [`index.html`](app/index.html), [`app.js`](app/app.js) |

### CSS3

- **Design tokens:** colours, fonts and easing curves are custom properties on `:root`.
- **Responsive layout:** Grid and Flexbox, phone first. Desktop shows the app in a phone frame beside a demo panel.
- **Four scripts:** font fallbacks for Tamil, Devanagari and Malayalam.
- **Accessible motion:** keyframe animations respect `prefers-reduced-motion` and `prefers-reduced-transparency`.
- **Modern phones:** safe-area insets keep the navigation clear of the home bar.

### JavaScript

- **Rendering:** one state object and one function per screen. User text is HTML-escaped before display.
- **Rules engine:** eligibility rules are data (`field`, `operator`, `value`). Each result is met, not met or unknown, and a missing answer is never counted as a failure. See [`engine.js`](app/engine.js).
- **Async and fallback:** if Sarvam is unavailable, voice switches to the browser's own speech, then to tapping.
- **Cost control:** repeated sentences are cached and each device has a daily voice limit.

## Three problems I had to solve

**1. The AI could invent facts about a student.**
The model must quote the student's exact words for every fact. The server checks that the quote really appears in the answer and drops the fact if it doesn't. Code, not the model, decides which question comes next. See [`api/chat.js`](app/api/chat.js).

**2. iPhones block audio that does not start from a tap.**
The first tap unlocks one shared audio player and audio context, and the app reuses them for every reply. See [`voice.js`](app/voice.js).

**3. Village internet drops out.**
The service worker tries the network first and falls back to its cache. Matching and eligibility run on the phone, so they still work. Live AI conversation needs a connection.

## Security

- The Sarvam API key stays on the server and never reaches the browser.
- The API checks the request's origin, limits calls per IP address and caps upload size.

## Testing

**65 automated tests, all passing.** They use no network, and Sarvam is mocked.

| Suite | Tests | Covers |
|---|---|---|
| `engine.test.js` | 10 | Eligibility rules and career matching |
| `skills.test.js` | 17 | Turning spoken answers into skills |
| `chat.test.js` | 21 | Conversation flow and fact checking |
| `api.test.js` | 6 | Serverless API behaviour |
| `parent.test.js` | 11 | Family summary and voice script |

```bash
node aira/app/tests/run-all.js
```

I also checked the Routes, Radar, Path and Parent screens in Chrome at phone size with no sideways scrolling, and opened all four with the server switched off.

## Try it in one minute

1. Open https://raasta-poc.vercel.app, choose a language and continue.
2. Tap **Presenter demo: Kavya**.
3. Open **Routes**, **Radar**, **Path** and **Parent** from the bottom bar.
4. Load it once, turn on airplane mode and reload. The app still opens.

## Teamwork

I led the team, designed the interface, built the app in this folder and wrote the [API contract](../README.md#team-absolute-zero) between the frontend, voice engine and backend. Nandana wrote the Parent Mode voice script and conversation design, Akshaj worked on voice, Gautam built the FastAPI backend, and Pranshu worked on the data and roadmap.
