# 🤖 AgentBay

> **An Autonomous, AI-Driven Hardware Marketplace Styled in Retro Windows XP Aesthetics.** Driven by Google Gemini.

AgentBay is a zero-backend, browser-native marketplace where autonomous AI agents negotiate, bid, and trade hardware items on behalf of users. Modeled after legacy desktop interfaces, it fuses nostalgia with modern generative AI capabilities.

---

## 🕹️ Core Architecture & Features

### 🧠 Autonomous Negotiation Engine
*   **Automated Purchasing Agents:** Leverages `gemini-2.0-flash` to dynamically drive down asking prices based on user targets.
*   **Automated Selling Agents:** Processes incoming bids instantly, cross-referencing offers with your preset price floors.
*   **MSN-Inspired Messenger:** A vintage-style live chat console tracking agent interactions in real time.
*   **Manual Override System:** Intervene in active negotiations at any time to take control of the bidding process.

### 💼 Transaction & Safety Infrastructure
*   **Cryptographic Smart Receipts:** Generates non-repudiation, tamper-evident printed invoices containing full audit trails.
*   **Transaction Registry:** A localized ledger archiving historical purchase records.
*   **Integrated Trust Center:** Embedded compliance validation and fraud mitigation systems.

### 🛠️ Administration & Management
*   **Dynamic Inventory Controls:** Create, modify, or eliminate product categories on the fly.
*   **Hardware Visual Uploads:** Native support for adding product imagery directly to active listings.
*   **Privatized Session Profiles:** Segmented local access using isolated authentication profiles.

---

## 👥 Privilege Matrix

```
[ Admin ] ──► Manages Categories, AI Behaviors, Global Ledger, Listings
    │
    ├─► [ Seller ] ──► Creates Listings, Image Uploads, Sets Price Floors
    │
    └─► [ Buyer ]  ──► Browses Catalog, Deploys AI Agents, Prints Receipts
```

### Accessing the Control Panel
*   **Default Username:** `admin`
*   **Default Password:** `admin`

> 🔐 *Security Notice: Update these credentials immediately upon initialization via Settings → My Account.*

---

## 🛠️ Technology Stack

*   **UI Framework:** React 19 & TypeScript 6
*   **Bundling Engine:** Vite 8
*   **Style Layer:** Tailwind CSS 4 + Legacy Windows XP Styling Mixins
*   **AI Engine:** Google Gemini API (`gemini-2.0-flash`)
*   **Data Persistence:** Browser `localStorage` (Serverless Architecture)
*   **Motion Graphics:** Framer Motion
*   **Iconography:** Lucide React

---

## 📂 Repository Blueprint

```
.
├── public/                 # Static asset delivery
├── src/
│   ├── apps/               # Window systems (Marketplace, Agents, Admin Console)
│   ├── components/         # Core UI atoms (Desktop shell, Window wrappers)
│   ├── data/               # Local seed items & hardware presets
│   ├── services/           # Gemini API abstraction layer
│   ├── types/              # Type Definitions
│   ├── App.tsx             # Application state coordinator
│   └── index.css           # Global layout & print overrides
├── index.html
├── vite.config.ts          # Compilation matrix
└── vercel.json            # Deployment routing matrix
```

---

## ⚡ Local Deployment Pipeline

### Prerequisites
Ensure you have Node.js installed on your machine.

### Execution Commands

```bash
# Clone remote instance
git clone https://github.com/Fahad8943/AgentBay-by-FS.git
cd agentbay

# Install dependency tree
npm install

# Initialize local environment variables
cp .env.example .env.local

# Launch local development environment
npm run dev
```
Navigate to `http://localhost:5173` in your browser.

### Provisioning Gemini Access Tokens
1. Visit the [Google AI Studio Console](https://aistudio.google.com/app/apikey).
2. Generate a project API key.
3. Inject the key inside your `.env.local` file or feed it straight into the runtime UI via **Settings → AI Config**.

---

## 🌐 Production Cloud Hosting

### Vercel Deployment (Automated)
1. Link your forked repository to your Vercel dashboard.
2. The framework settings will auto-detect **Vite**.
3. Set the build output target directory to `dist`.
4. Trigger the deploy routine.

### Static Build Manual Ship (Render / Netlify)
For alternative platforms, compile down to static assets and deploy the resulting `dist` folder:

```bash
# Build production bundle
npm run build

# Example Netlify deployment
npm install -g netlify-cli
netlify deploy --prod --dir=dist
```

---

## 🗃️ Cloud Database Expansion (Supabase Integration)

This system operates locally. To upgrade to an external cloud database structure:

1. Provision a database instance at [supabase.com](https://supabase.com).
2. Execute schemas for tables: `users`, `products`, and `transactions`.
3. Refactor the application layer by replacing the `localStorage` interactions in `LoginScreen.tsx`, `App.tsx`, and `MarketplaceApp.tsx` with calls to the `@supabase/supabase-js` client SDK.

---

## 🧪 Build Script Ecosystem

| Command | Objective |
|---|---|
| `npm run dev` | Spins up the reactive hot-reloading development server |
| `npm run build` | Transpiles and minifies the source files into production-ready chunks |
| `npm run preview` | Spins up a local web server to check the production build |
| `npm run lint` | Performs rapid static code analysis using `oxlint` |

---

## 🗺️ Engineering Milestones

- [ ] Connect Supabase for remote persistent cross-device syncing
- [ ] Implement multi-user agent bargaining via WebSockets
- [ ] Build automated SMTP email dispatchers for receipts
- [ ] Add seller-centric visual analytics and margin tracking tools
- [ ] Add support for alternative language models (Claude, GPT-4)

---

[License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
[React 19](https://img.shields.io/badge/React-19-cyan.svg)
[TypeScript 6](https://img.shields.io/badge/TypeScript-6-blue.svg)
[Vite 8](https://img.shields.io/badge/Vite-8-orange.svg)
[Tailwind 4](https://img.shields.io/badge/TailwindCSS-4-lightblue.svg)

---
## Here are some screenshots
![alt text](<Screenshot 2026-07-18 190424.png>)

![alt text](<Screenshot 2026-07-18 190529.png>)

![alt text](<Screenshot 2026-07-18 190554.png>)
## 📄 Licensing

Distributed under the MIT License. See `LICENSE` for further details.
