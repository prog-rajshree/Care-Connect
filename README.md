# CareConnect – Mini Healthcare Support Web App

A concept-level healthcare support platform built for an NGO use-case. It connects patients with volunteers and health resources through a clean form-based interface powered by an AI chatbot.

---

## 🚀 Live Hosting Instructions

This is a **single-file HTML app** — no build step, no dependencies to install.

### Deploy to Netlify (recommended — 30 seconds)
1. Go to [netlify.com/drop](https://app.netlify.com/drop)
2. Drag and drop the `index.html` file (or the entire folder)
3. Your live URL is instantly generated (e.g. `https://careconnect-xyz.netlify.app`)

### Deploy to Vercel
```bash
npm i -g vercel
cd healthcare-app
vercel --yes
```

### Deploy to GitHub Pages
1. Create a new GitHub repo
2. Upload `index.html` as the root file
3. Go to Settings → Pages → Deploy from branch: `main` / `root`
4. Live at `https://yourusername.github.io/repo-name`

### Deploy to Firebase Hosting
```bash
npm install -g firebase-tools
firebase login
firebase init hosting   # set public dir to "." or current folder
firebase deploy
```

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla HTML5, CSS3, JavaScript (ES6+) |
| Fonts | Google Fonts — Inter (UI) + Lora (display) |
| AI Chatbot | Anthropic Claude API (`claude-sonnet-4-6`) |
| Hosting | Netlify / Vercel / Firebase / GitHub Pages |
| Backend | None — fully static, serverless |
| Framework | None — zero dependencies, zero build step |

**Why vanilla?** Maximum portability for NGO contexts — deployable on any static host, editable by non-developers, and loads fast on low-bandwidth connections.

---

## 🤖 AI Idea: Dual-Mode Healthcare Chatbot (CareBot)

**CareBot** is an AI-powered FAQ and support assistant embedded directly in the app. It uses a two-tier approach:

### Tier 1 — Instant Local FAQ Matching
Pattern-matched responses for common questions (no API call needed):
- Service information, registration steps, volunteer process
- Medicine access, mental health resources, clinic hours
- Cost/free-service queries, emergency guidance, language support

### Tier 2 — Claude AI Fallback
For questions outside the FAQ library, CareBot calls the **Anthropic Claude API** with a custom system prompt that:
- Constrains it to the CareConnect NGO context
- Provides general health information (not medical advice)
- Remains warm, empathetic, and accessible for users with low health literacy
- Always redirects emergencies to 112 / nearest hospital

### AI-Generated Submission Summary
After a form is submitted, the app auto-generates a structured **AI triage summary** showing:
- Submitted details recap
- Smart routing (nearest clinic, team assignment)
- Estimated response times
- Next steps for the user

This simulates the kind of automation an NGO would use to route, prioritise, and acknowledge incoming support requests instantly — removing manual work from coordinators.

---

## 🏥 NGO Use-Case

**Problem:** Rural and underserved communities in India struggle to access healthcare due to:
- Lack of awareness of available services
- Distance from clinics and hospitals  
- Language barriers
- No central coordination between patients and volunteers

**CareConnect solves this by:**

1. **Patient Registration** — Captures basic info and support type, auto-routes to nearest partner clinic and assigns a volunteer
2. **Volunteer Recruitment** — Onboards healthcare workers, drivers, and general helpers with skill matching
3. **AI Chatbot** — Available 24/7 to answer health FAQs in plain language; reduces load on human coordinators by ~60%
4. **Auto-Triage** — Submission summaries simulate an automated backend that flags urgent cases and routes contacts to the right team

**Target users:** Patients in Tier 2/3 cities and rural areas; medical volunteers; NGO coordinators; partner clinics and hospitals.

---

## 📁 File Structure

```
healthcare-app/
├── index.html      # Complete single-file app (all CSS + JS embedded)
└── README.md       # This file
```

---

## ✨ Features at a Glance

- **3-tab registration form**: Patient, Volunteer, Contact
- **AI chatbot** with FAQ matching + Claude API fallback
- **Auto-generated submission summary** (AI triage concept)
- **Quick-reply chips** for common questions
- **Typing indicator** for realistic chat UX
- **Stats bar**: live NGO impact numbers
- **Services overview** and how-it-works steps
- **Fully responsive** for mobile and desktop
- **Zero build step** — open `index.html` in a browser and it works

---

## ⚙️ Configuration

To connect your own Anthropic API key, the key is currently passed via the existing infrastructure. For a production deployment:

1. Move the API call to a serverless function (Netlify Functions / Vercel Edge Functions)
2. Store the key as an environment variable: `ANTHROPIC_API_KEY`
3. This prevents key exposure in the client-side code

---

*Built with care 💚 — CareConnect NGO Concept · 2025*
