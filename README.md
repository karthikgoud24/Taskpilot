# TaskPilot — AI-Powered Browser Automation Agent

**A human-in-the-loop AI agent that converts natural-language requests into user-approved movie ticket booking workflows on BookMyShow.**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Chrome](https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?logo=googlechrome&logoColor=white)
![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-8E75B2)
![OpenAI](https://img.shields.io/badge/AI-OpenAI-412991)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)

## Overview

TaskPilot bridges natural-language understanding and real-world browser automation. Users describe their booking requirements in plain English, and the agent extracts structured intent, resolves missing information, requests approval, and executes supported browser actions directly inside Chrome.

The project combines LLM-based intent extraction with deterministic browser execution, schema validation, context management, and human oversight. The standalone extension requires no local backend and is designed to stop before checkout or payment.

## Example Workflow

> Find two tickets for a movie in Hyderabad tomorrow evening.

1. Extract booking requirements from the request.
2. Ask clarifying questions about missing movie, showtime, or seat preferences.
3. Present a structured booking summary for user approval.
4. Open BookMyShow after explicit approval.
5. Identify matching showtimes and available seats.
6. Select suitable adjacent seats when the layout is supported.
7. Hand control back to the user before checkout.

## Key Features

| Feature | Description |
|---|---|
| Natural-language understanding | Converts conversational requests into structured booking parameters. |
| Multi-provider AI | Supports Google Gemini and OpenAI with configurable models. |
| Context management | Retains requirements across clarification turns. |
| Human-in-the-loop approval | Requires explicit approval before opening BookMyShow. |
| Browser automation | Inspects and interacts with supported page elements. |
| Showtime selection | Chooses the earliest visible show within the requested time window. |
| Seat selection | Identifies adjacent available seats near the row center in the preferred category. |
| Execution validation | Checks city and date consistency across booking routes. |
| Live activity monitoring | Displays execution progress through the popup and side panel. |
| Safety guardrails | Blocks recognized payment actions and pauses on unsupported workflows. |
| Standalone architecture | Runs inside Chrome without a local server. |

## System Architecture

```mermaid
flowchart TD
    A[User Request] --> B[Chrome Extension UI]
    B --> C[AI Intent Extraction]
    C --> D[Schema Validation]
    D --> E{Requirements Complete?}
    E -->|No| F[Clarification]
    F --> C
    E -->|Yes| G[Booking Summary]
    G --> H{User Approval}
    H -->|Rejected| J[Stop]
    H -->|Approved| I[Service Worker / Task Manager]
    I --> K[Content Scripts]
    K --> L[Page Inspection and Route Validation]
    L --> M{Supported and Safe?}
    M -->|Yes| N[Showtime and Seat Selection]
    M -->|No| P[Manual Handoff]
    N --> P
    P --> Q[User Reviews and Completes Checkout]
```

| Component | Responsibility |
|---|---|
| Extension UI | Request input, clarification, approval, settings, and live activity. |
| AI layer | Provider communication and structured intent validation. |
| Service worker | Task orchestration, tab management, and message security. |
| Content scripts | DOM inspection and controlled browser interactions. |
| Validation layer | Route, city, date, showtime, and seat matching. |
| Storage layer | Provider configuration and extension preferences. |

## Agent Design

**Understand → Clarify → Validate → Approve → Execute → Verify → Handoff**

### Structured Intent Extraction

The AI layer extracts booking parameters including `movie`, `city`, `location`, `cinema`, `date`, `timeRange`, `ticketCount`, `seatCategory`, and optional `maxTotal`. Schema validation constrains the model output to structured parameters rather than arbitrary executable instructions.

### Context-Aware Clarification

Missing critical requirements are requested before browser execution. Previously collected information is retained across clarification turns.

### Deterministic Browser Execution

The LLM handles language understanding, while application-defined logic controls browser interactions. This separation makes supported actions easier to validate, debug, and test.

### Execution Verification

TaskPilot recognizes BookMyShow city route codes, preserves verified city context, and checks date consistency across supported ticket, seat-map, and food routes. Uncertain or unsupported states trigger a manual handoff.

### Human-in-the-Loop Safety

Explicit approval is required before browser execution. The agent is designed to stop before checkout and avoid sensitive interactions involving passwords, OTPs, and payment details.

## Technology Stack

| Category | Technologies |
|---|---|
| Languages | TypeScript, JavaScript |
| Frontend | React, HTML, CSS |
| AI integration | Google Gemini API, OpenAI API |
| Browser automation | Chrome Extension APIs, Content Scripts, DOM APIs |
| Extension architecture | Manifest V3, Service Workers |
| Build tooling | Vite |
| Testing | Node.js Test Runner, tsx |
| Legacy backend | Node.js, Express, Socket.IO |
| Legacy automation and persistence | Playwright, SQLite |

## Getting Started

### Prerequisites

- Node.js 22.13+ (Node.js 24 LTS recommended)
- Google Chrome
- Google Gemini or OpenAI API key

### 1. Install and Build

From the repository root:

```bash
npm install
npm run build
```

### 2. Load the Extension

1. Open `chrome://extensions`.
2. Enable **Developer mode**.
3. Click **Load unpacked**.
4. Select the generated `dist/` directory, not `browser-extension/`.

### 3. Configure the AI Provider

Open TaskPilot and navigate to **Settings**.

- Select Google Gemini or OpenAI.
- Enter your API key.
- Optionally configure the model, timezone, preferred time range, and seat category.
- Save settings and click **Test connection**.

### 4. Start a Task

Open the popup or **Live panel** and enter a request:

```text
Find two tickets for a movie in Hyderabad tomorrow evening.
```

```text
Find three premium seats for a movie this Saturday after 6 PM.
```

Answer clarification questions, review the extracted requirements, approve the task, and monitor browser execution.

## Project Structure

```text
taskpilot/
├── browser-extension/
│   ├── manifest.json
│   ├── popup.html
│   ├── sidepanel.html
│   ├── options.html
│   └── src/
│       ├── ai/           # AI providers and schema validation
│       ├── background/   # Task orchestration and service worker
│       ├── content/      # Page inspection and browser actions
│       ├── shared/       # Route, showtime and seat matching
│       ├── storage/      # Extension configuration
│       └── ui/           # React interfaces
├── test/                 # Unit and safety tests
├── server/               # Legacy local backend
├── web/                  # Legacy dashboard
├── demo/                 # Local booking simulation
├── dist/                 # Generated extension bundle
├── vite.extension.config.js
└── start.bat
```

## Testing and Validation

The repository includes automated unit and safety tests for agent behaviour and execution constraints.

```bash
npm test
npm run typecheck
```

The testing strategy focuses on structured intent validation, requirement handling, booking context, matching logic, and safety boundaries. Live production end-to-end verification remains outstanding.

## Engineering Challenges

- **Ambiguous requests:** Multi-turn clarification resolves missing information instead of silently assuming preferences.
- **Dynamic web interfaces:** Page inspection and route recognition support controlled interaction with changing browser states.
- **Context consistency:** City and date checks help prevent unintended booking selections during navigation.
- **Safe automation:** Separating model output from browser actions limits execution scope and supports explicit approval and manual handoff.

## Security and Privacy

- Provider API keys are stored separately in trusted Chrome extension storage and used by the service worker.
- Booking requests are sent to the configured AI provider for intent extraction.
- Browser execution requires explicit user approval.
- The agent is designed not to enter passwords, OTPs, or payment information.
- CAPTCHAs, queues, and access restrictions are not bypassed.
- Unsupported layouts or uncertain states trigger manual handoff, including at the optional food-and-beverages screen.

## Current Limitations

- The standalone extension currently targets BookMyShow.
- Website layout changes may affect browser automation.
- Seat selection depends on accessible page controls and supported layouts.
- Payment and sensitive-field checks are rule-based and may miss unconventional controls or embedded payment frames. User supervision is required.
- The live BookMyShow workflow has not been fully verified end-to-end in production.
- Users must manually review booking details and complete checkout.

TaskPilot is an engineering prototype, not a production ticket purchasing service. Review the target website's terms of service before using automation.

## Future Improvements

- Improved browser state recognition and recovery.
- Vision-assisted understanding of complex seat maps.
- Stronger execution policies and action validation.
- Automated end-to-end testing across booking scenarios.
- Structured execution traces and agent evaluation metrics.
- Reusable browser automation for additional websites.
- Improved budget-aware showtime and seat selection.

## Legacy Development Prototype

The repository retains an earlier Express, React, Socket.IO, and Playwright-based implementation for development and testing against a bundled booking simulation. The standalone extension does not depend on this backend.

Copy `.env.example` to `.env`, configure `GEMINI_API_KEY`, and run:

```bash
npm run dev
```

Open `http://127.0.0.1:5173`. Windows users can also use `start.bat`.

Example demo request:

```text
Book 2 Gold tickets for Sky Harbour at 7 PM today, under ₹800.
```

The legacy prototype sends requests, answers, and masked visible page text to Gemini during agent steps. Never commit `.env`. Local legacy state is stored in `data/` and `.taskpilot-browser-profile/`.

---

**TaskPilot explores how language models, structured decision-making, deterministic browser execution, and human oversight can be combined to build practical AI agents.**
