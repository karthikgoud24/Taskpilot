# TaskPilot

A visible, user-approved movie ticket booking assistant for **BookMyShow**, built primarily as a **standalone Chrome Extension (Manifest V3)** with an optional legacy local dashboard/Playwright prototype for development and testing.

TaskPilot parses natural-language booking requests using **Google Gemini** or **OpenAI**, asks clarifying questions for missing details, waits for your explicit approval before opening BookMyShow, navigates showtimes and seat maps visibly in your browser, and **always stops before checkout or payment**.

---

## Key Features

- **Standalone Chrome Extension (`dist/`)** — Runs entirely inside Chrome via popup, side panel (`Live panel`), options page (`Settings`), and service worker; no local server or external browser process required.
- **Multi-Provider AI Parsing** — Supports **Google Gemini** (default `gemini-3.5-flash-lite`) and **OpenAI** (default `gpt-4.1-mini`), with a **Test connection** check and isolated API key storage in Chrome extension storage.
- **Human-in-the-Loop Approval** — Clarifies missing requirements (`movie`, `city`, `date`, `ticketCount`, `timeRange`, and `seatCategory`) and presents the parsed booking summary for approval before opening BookMyShow.
- **Smart Showtime & Seat Selection** — Chooses the earliest visible show within your requested time window and selects an adjacent block of available seats near the row center for your chosen category.
- **City & Date Verification** — Recognizes BookMyShow city route codes (e.g., `hyd`), preserves the verified city across subsequent booking routes, and pauses if a ticket, seat-map, or food route shows a different date than requested.
- **Strict Safety Handoff** — Stops before checkout/payment (including on the optional food-and-beverages screen), never enters passwords, OTPs, or payment details, and never attempts to bypass CAPTCHAs, queues, or access restrictions.

---

## Quick Start (Chrome Extension)

### Prerequisites

- **Node.js** `>= 22.13` (Node.js 24 LTS recommended)
- **Google Chrome** (with Developer Mode enabled for unpacked extensions)
- A **Google Gemini** or **OpenAI** API key

### 1. Install, Build, and Test

```bash
npm install
npm run build
npm test
```

> You can also run `npm run typecheck` to verify both the legacy server and extension TypeScript configs.

### 2. Load the Extension in Chrome

1. Open `chrome://extensions` in Chrome.
2. Enable **Developer mode** (top-right toggle).
3. Click **Load unpacked** and select the generated **`dist/`** directory.
   - *Note:* Select `dist/`, not `browser-extension/` (which contains unbundled TypeScript/TSX source files).

### 3. Configure Your AI Provider

1. Open the TaskPilot popup and click **Settings** (or open the extension options page).
2. Choose **Google Gemini** or **OpenAI**, paste your API key, and optionally adjust the model or booking defaults (`timezone`, `preferredTimeRange`, `defaultSeatCategory`).
3. Click **Save settings** and use **Test connection** to verify your key.

### 4. Start a Booking Task

1. Open the TaskPilot popup or click **Live panel** to open the side panel.
2. Enter a natural-language request, for example:
   ```text
   Find two tickets for a movie in Hyderabad tomorrow evening.
   ```
3. Answer any follow-up questions (such as showtime range or seat category if omitted).
4. Review the parsed booking details and approve to let TaskPilot open and navigate BookMyShow.

---

## How the Booking Flow Works

1. **Requirement Extraction** — TaskPilot sends your request to the configured AI provider to extract structured fields (`movie`, `city`, `location`, `cinema`, `date`, `timeRange`, `ticketCount`, `seatCategory`, `maxTotal`).
2. **Clarification & Approval** — Any missing critical fields are requested in the UI before any tab is opened. Once complete, you approve the request.
3. **Visible Browser Navigation** — TaskPilot opens BookMyShow in a browser tab, displays live task activity in the popup/side panel, and lets you focus the active tab at any time.
4. **Showtime & Seat Map Handling** — TaskPilot selects the earliest visible show in your preferred range. If the seat map exposes accessible seat controls, it may scroll or adjust zoom to inspect the layout and pick an adjacent block near the row center.
5. **Manual Handoff** — If a seat category or layout cannot be identified safely, or once seats are selected (or on the food-and-beverages screen), TaskPilot pauses and asks you to review and complete checkout manually.

---

## Project Structure

```text
taskpilot/
├── browser-extension/        # Standalone MV3 Chrome extension source
│   ├── manifest.json         # Extension manifest (v0.2.0)
│   ├── popup.html / sidepanel.html / options.html
│   └── src/
│       ├── ai/               # Gemini & OpenAI API client + schema validation
│       ├── background/       # Service worker, task manager, tab & message security
│       ├── content/          # BookMyShow page inspection & DOM actions
│       ├── shared/           # Route parsing, city codes, movie/showtime/seat matching
│       ├── storage/          # Chrome extension storage helpers
│       └── ui/               # React popup, side panel, and settings UI
├── server/                   # Legacy local Express + Socket.IO + Playwright backend
├── web/                      # Legacy local React dashboard UI
├── demo/                     # Bundled local demo booking site
├── test/                     # Unit & safety tests (node:test via tsx)
├── dist/                     # Built Chrome extension bundle (generated by npm run build)
├── vite.extension.config.js  # Vite build config for the Chrome extension
└── start.bat                 # Windows launcher for the legacy local prototype
```

---

## Available Scripts

| Script | Description |
| :--- | :--- |
| `npm run build` | Bundles the standalone Chrome extension into `dist/` |
| `npm test` | Runs the test suite (`test/*.test.ts`) with `tsx --test` |
| `npm run typecheck` | Runs `tsc --noEmit` for both root and `tsconfig.extension.json` |
| `npm run dev` | Starts the legacy backend server and local Vite web dashboard concurrently |
| `npm run dev:server` | Starts only the legacy backend server (`server/index.ts`) |
| `npm run dev:web` | Starts only the legacy web dashboard on `http://127.0.0.1:5173` |

---

## Legacy Local Prototype (Optional)

The repository also retains an older local dashboard + Playwright/extension-bridge prototype in `server/`, `web/`, and `demo/` for local development and testing. **It is not required by the standalone Chrome extension** (`dist/` never connects to `127.0.0.1` or the legacy backend).

### Run on Windows

1. Install **Node.js 24 LTS** (`22.13+` works).
2. Create a Google AI Gemini API key and enable Gemini API access.
3. Double-click `start.bat` (or copy `.env.example` to `.env` and set `GEMINI_API_KEY`).
4. Open [http://127.0.0.1:5173](http://127.0.0.1:5173) and try a prompt against the bundled demo site:
   ```text
   Book 2 Gold tickets for Sky Harbour at 7 PM today, under ₹800.
   ```
   The demo flow ends in a handoff at **"Proceed to pay"**.

### Legacy Configuration (`.env`)

See `.env.example` for available variables:

- `GEMINI_API_KEY` — Google Gemini API key (required for legacy server)
- `GEMINI_MODEL` — Defaults to `gemini-3.5-flash-lite`
- `START_URL` — Starting URL (defaults to `https://in.bookmyshow.com/`)
- `ALLOWED_HOSTS` — Allowed hostnames (defaults to `bookmyshow.com`)
- `TIMEZONE` — Defaults to `Asia/Kolkata`
- `BROWSER_MODE` — `chrome-extension` or `playwright`

Local state for the legacy prototype is stored using Node's built-in `node:sqlite` in `data/` and browser state in `.taskpilot-browser-profile/`. Delete those folders to clear local legacy data.

> **Using a real site:** Review the target website's terms of service before configuring `START_URL` and `ALLOWED_HOSTS`, and do not use automation where prohibited.

---

## Safety, Privacy & Limitations

- **API Key & Data Handling:**
  - In the **Chrome extension**, provider API keys are stored separately in trusted Chrome extension storage and used only by the service worker when calling Gemini or OpenAI.
  - In the **legacy prototype**, your request, answers, and visible page text (with emails and long numbers masked) are sent to Gemini on each agent step. Never commit or share `.env`.
- **Payment & Secret Protection:** Blocking of payment actions and sensitive fields is keyword- and field-type-based, which may miss unconventional controls (such as icon-only buttons or embedded payment iframes). Always supervise the browser tab.
- **Verification Status:** The live BookMyShow showtime and seat-map flow has not been end-to-end verified in production; if TaskPilot encounters an unsupported layout, CAPTCHA, or queue, it pauses for manual completion.
