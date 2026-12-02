<div align="center">
  <img src="assets/banner.svg" alt="Wanderlust 3D banner" width="100%" />
  <h1>Wanderlust 3D</h1>
  <p><strong>Find Your Next Somewhere</strong></p>
  <p>An interactive travel-planning interface with a Three.js globe, curated destinations, travel packages, and a Git-inspired trip-task pipeline.</p>
  <p>
    <img src="https://img.shields.io/badge/license-not%20specified-lightgrey" alt="License not specified" />
    <img src="https://img.shields.io/badge/language-HTML5-orange" alt="HTML5" />
    <img src="https://img.shields.io/badge/frontend-vanilla%20JavaScript-yellow" alt="Vanilla JavaScript" />
    <img src="https://img.shields.io/badge/3D-Three.js-black" alt="Three.js" />
    <img src="https://img.shields.io/badge/style-Tailwind%20CSS-06B6D4" alt="Tailwind CSS" />
  </p>
</div>

## Demo

<!-- TODO: Add a real deployed demo URL or a short screen recording when one exists. -->

<!-- TODO: Add screenshot -> docs/screenshots/01-explore-desktop.png (Explore page with the interactive globe). -->

Screenshots are not included yet. See [`docs/screenshots/README.md`](docs/screenshots/README.md) for the exact captures to add.

## Overview

Wanderlust 3D is a single-document travel-planning frontend. It presents eight curated destinations and six sample travel packages, then lets visitors organize trip-related tasks in a browser-based workspace inspired by Git concepts such as branches, staging, commits, stash, amend, and revert.

The project combines destination discovery with a visual planning metaphor. It is currently a frontend prototype: it has no server, booking provider integration, user authentication, or remote data store.

## Key Features

- **Interactive 3D globe:** Three.js scene with orbit, fly-over, and night camera modes; zoom, auto-rotation, destination beacons, route arcs, grid, cloud, and city-light display controls.
- **Destination discovery:** Search and category filters across eight predefined destinations, with destination detail views and pinned places.
- **Travel packages:** Six predefined package cards with destination links and itinerary details.
- **Trip-task pipeline:** Create tasks and organize them into Working, Staged, Committed, and Stashed states.
- **Branch-style organization:** Create, switch, rename, delete, and merge trip branches.
- **Git-inspired recovery controls:** Stash/pop, amend, revert, commit log, and editable ignore-rule examples.
- **Browser persistence:** Application state is saved in `localStorage` under `wanderlust_3d_git_state_v2`.
- **Responsive interface:** Collapsible desktop sidebar, mobile navigation, scroll reveals, animated counters, and interactive destination cards.
- **Commit-summary panel:** Generates a Conventional Commit-style summary from staged task data in local JavaScript.

> [!NOTE]
> The interface labels the commit-summary panel as “Gemma 3 / Ollama”, but the current implementation does not connect to Ollama or run a language model. It formats a summary from the staged tasks using local JavaScript. Similarly, the contact form performs client-side validation and displays a success message; it does not transmit the inquiry.

## System Architecture

```mermaid
flowchart TD
    U[Visitor] --> H[index.html]
    H --> UI[HTML sections and Tailwind styles]
    H --> JS[Vanilla JavaScript application]
    JS --> DATA[In-memory destination and package data]
    JS --> STATE[Application state]
    STATE <--> LS[(Browser localStorage)]
    JS --> THREE[Three.js WebGL globe]
    THREE --> TEX[External Three.js texture assets]
    H --> CDN[Tailwind, Lucide, Google Fonts CDNs]
```

- `index.html` contains the page markup, styling, data catalogs, and application logic; there is no separate backend entry point.
- Vanilla JavaScript manages navigation, filters, task stages, branch operations, modals, and rendering.
- `localStorage` persists the browser workspace on the same browser and origin.
- Three.js renders the globe and its visual layers; procedural textures provide fallbacks if remote texture downloads fail.
- External libraries, fonts, destination photography, and some globe textures are loaded from third-party URLs.

## Tech Stack

| Category | Technology | Version / source |
|---|---|---|
| Markup | HTML | HTML5 document |
| Styling | Tailwind CSS | CDN build; no pinned version in the file |
| Application logic | Vanilla JavaScript | Browser runtime; no framework or package manifest |
| 3D rendering | Three.js | r128 CDN build |
| Icons | Lucide | `lucide@latest` CDN reference; not pinned |
| Fonts | Plus Jakarta Sans, Cinzel, JetBrains Mono | Google Fonts stylesheet |
| Persistence | Web Storage API | `localStorage` |
| Testing | Node.js syntax check | No automated test suite or test runner is configured |

Main technology icons: [HTML5](https://skillicons.dev/icons?i=html), [JavaScript](https://skillicons.dev/icons?i=js), [Tailwind CSS](https://skillicons.dev/icons?i=tailwind), [Three.js](https://threejs.org/).

## Project Structure

```text
.
├── index.html                 # Complete single-file application
├── README.md                  # Project documentation
├── assets/
│   └── banner.svg             # Generated project banner; replaceable with a design asset
└── docs/
    └── screenshots/
        └── README.md          # Screenshot capture checklist
```

## Getting Started

### Prerequisites

- A modern browser with JavaScript and WebGL enabled (Chrome, Edge, Firefox, or Safari recommended).
- Internet access for the CDN-hosted libraries, Google Fonts, destination images, and external globe textures. Procedural globe textures are used as a fallback when remote texture loading fails.
- Python 3 (optional) or another static HTTP server. No Node package installation is required.

### Run locally

1. Clone or download this repository.
2. Open a terminal in the project directory.
3. Start a local static server:

   ```bash
   python -m http.server 8000
   ```

4. Open [http://localhost:8000](http://localhost:8000) in your browser.

You can also open `index.html` directly, but serving it over HTTP is the recommended way to test browser storage and external assets consistently.

### Configuration

The current project reads no environment variables and requires no `.env` file. There is no `.env.example` because no environment configuration is present in the source.

> [!WARNING]
> Do not add API keys or private credentials to `index.html`. This is a client-side application, so any value shipped in the page source is visible to visitors.

## Usage

1. Open **Explore** to view the globe and featured destinations.
2. Use the globe controls to zoom, rotate, change camera mode, adjust the solar angle, or toggle visual layers.
3. Open **Destinations** to search by name or filter by category. Pin destinations to keep them in the sidebar.
4. Open **Travel Packages** to browse the six sample packages.
5. Open **My Tasks & Pipeline** to add a travel task, choose its branch, priority, date, and initial stage, then move it through the pipeline.
6. Use branch controls to create and manage separate trip plans. Workspace changes are stored in the current browser's `localStorage`.

The seeded catalog contains eight destinations: Hunza Valley, Skardu & Deosai, Zermatt & Swiss Alps, Baa Atoll Reserve, Kyoto & Japanese Alps, Cappadocia & Lycia, Dolomites & Amalfi, and Highlands & Aurora.

## API Reference

There is no application API or backend endpoint in the current repository. The page uses browser APIs and third-party static asset/CDN URLs only.

## Deployment

The application is a static HTML page and can be hosted by any static web host or web server. Deployment configuration for a specific provider is not included. Upload `index.html` (and the accompanying README/assets if desired) to the host's public web root. No build step or server-side runtime is defined in the project.

## Testing & Quality

No automated unit, integration, or end-to-end tests, linter configuration, type checker, package scripts, or CI workflow are present in the supplied project.

The inline JavaScript was checked with Node.js using `node --check` during README preparation. A browser screenshot run was not possible in the available environment because the Playwright Chromium executable was not installed. This syntax check does not replace testing in a real browser with WebGL enabled.

## Security & Limitations

- There is no authentication, authorization, server-side validation, or backend API.
- Trip data is stored in browser `localStorage`; it is not synchronized across devices and can be cleared by the user or browser.
- The contact form does not send data to a service despite its success-state wording.
- The Gemma/Ollama panel does not call a model. Do not treat its generated commit text as AI output.
- The “live” globe presentation is a client-side visualization. Cloud imagery is procedurally generated, and some Earth textures are downloaded from static URLs; this is not a live satellite feed.
- Destination and package content is hard-coded sample data. Package cards do not complete real bookings or payments.
- Third-party CDN assets and remote images may fail to load or change independently of this repository.
- The page includes example ignore rules containing sensitive-looking filenames; these are display examples, not actual files or a security control.

## Challenges & Learnings

The following are implementation characteristics visible in the supplied source; the project owner should confirm whether they reflect the intended design decisions:

- The globe creates procedural fallback textures before attempting remote texture loads, allowing a basic visual scene to render when those downloads fail. <!-- TODO: Confirm this was an intentional reliability requirement. -->
- A single HTML document contains the interface, static catalogs, state management, and rendering logic. <!-- TODO: Confirm whether the single-file structure is intentional or temporary. -->
- The task workspace maps Git concepts onto trip-planning actions and persists its state locally. <!-- TODO: Confirm the intended workflow and terminology. -->

## Roadmap

- [ ] Add real screenshots for desktop Explore, Destinations, Trip Pipeline, and mobile Explore views.
- [ ] Connect the commit-summary panel to a real local Ollama endpoint, or rename it to make the local template-based behavior explicit.
- [ ] Connect the contact form to a real submission service or remove the claim that inquiries are sent.
- [ ] Add automated browser tests for navigation, task transitions, branch operations, and persistence.
- [ ] Pin CDN dependency versions and document supported browser versions.
- [ ] Add a license file and identify the project owner and public demo URL.

## License

<!-- TODO: Confirm the intended license and add a matching LICENSE file. No LICENSE file was included with the supplied HTML. -->

No license is specified in the supplied project. Until the owner adds a license, reuse and redistribution permissions are not defined.

## Author

- **Author:** <!-- TODO: Add your name. -->
- **GitHub:** <!-- TODO: Add your GitHub username/profile URL. -->
- **LinkedIn:** <!-- TODO: Add your LinkedIn URL. -->

Acknowledgements: Three.js, Tailwind CSS, Lucide, Google Fonts, Unsplash image URLs, and the Three.js example texture assets are referenced by the application. Their respective licenses and usage terms apply.
