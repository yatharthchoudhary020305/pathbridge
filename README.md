# 🌉 PathBridge — Opportunity Access for Every Student

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/)
![Vercel Deployment](https://img.shields.io/badge/Deployment-Vercel%20Ready-black?style=flat&logo=vercel)
![License](https://img.shields.io/badge/License-MIT-blue.svg)
![Target Users](https://img.shields.io/badge/Focus-Tier--2%2F3%20%26%20Rural%20Bharat-emerald)

> **Hackathon Track:** Education, Social Inclusion & Public Good  
> **Problem:** 250M+ students in smaller towns, low-income households, or first-generation college backgrounds miss out on thousands of crores in scholarships, fellowships, and internships because information is scattered, eligibility rules are confusing, and 64% of applications get rejected due to avoidable document mistakes.  
> **Our Solution:** A personalized opportunity discovery platform with plain-language eligibility, automated document pre-audits, WhatsApp omnichannel access, vernacular SOP drafting, and reusable student profile vaulting.

---

## 🚀 Live Demo & Quick Start

### Option 1: Run Locally
```bash
# Clone the repository
git clone https://github.com/<your-username>/pathbridge.git
cd pathbridge

# Start local server (Python 3)
python3 -m http.server 3001

# OR using Node.js
npm start
```
Then open: **`http://localhost:3001`**

---

## ⚡ Deployment to Vercel (Step-by-Step)

### Step 1: Push to GitHub
```bash
# Initialize git (if not already done)
git init
git add .
git commit -m "feat: PathBridge production release"

# Link to your GitHub repository
git branch -M main
git remote add origin https://github.com/<your-username>/pathbridge.git
git push -u origin main
```

### Step 2: Deploy on Vercel
1. Go to [Vercel](https://vercel.com) and log in with your GitHub account.
2. Click **"Add New..."** → **"Project"**.
3. Select your `pathbridge` repository.
4. Leave the Framework Preset as **"Other"** (Vercel automatically detects `vercel.json` and static files).
5. Click **"Deploy"**.
6. Your platform will be live globally in under 30 seconds at `https://pathbridge-<your-username>.vercel.app`!

---

## 🌟 Key Features & Innovations

| Pillar | How PathBridge Solves It |
| :--- | :--- |
| **🎯 Dynamic Eligibility Engine** | Matches students based on education level, annual family income, state domicile, and affirmative categories (Girls in STEM, SC/ST/OBC, First-Gen) with a real-time **Match Score (%)**. |
| **🗣️ "Aam Bhasha" Rules Explainer** | Decodes complex 15-page government guidelines into clear, simple colloquial summaries with a critical **"Kab Reject Hogi?" (Common Mistakes Warning)**. |
| **🛡️ AI Document Pre-Audit** | Scans income certificates, marksheets, and residence documents *before submission* to flag expired dates (>12 months), authority seal omissions, or name discrepancies. |
| **💬 WhatsApp AI Assistant** | Low-bandwidth, mobile-first conversational bot supporting Hindi, Hinglish, and English voice/text queries. |
| **✍️ Vernacular SOP Drafter** | Converts raw stories written in simple Hindi into formal, committee-targeted English Statements of Purpose (SOPs). |
| **🗂️ Reusable Profile Vault** | Stores verified credentials locally and copies formatted clips for 1-click auto-fill into external government portals. |
| **🏫 Institutional Hub (B2B SaaS)** | Enables rural colleges, placement cells, and NGOs to track cohorts, disbursement rates, and trigger bulk WhatsApp reminders. |

---

## 🛠️ Project Structure
```text
project1/
├── index.html          # Main single-page application (Responsive, Bilingual, Accessible)
├── 404.html            # Custom Vercel 404 fallback page
├── vercel.json         # Vercel deployment routes, security headers & caching config
├── package.json        # Project metadata, scripts & dependencies
├── manifest.json       # PWA Web App Manifest for mobile installation
├── robots.txt          # Search engine crawler permissions
├── sitemap.xml         # SEO sitemap
├── .gitignore          # Git exclusion rules
└── README.md           # Documentation, pitch deck, and deployment guide
```

---

## 🏆 Hackathon Pitch Script (3-Minute Winning Walkthrough)

- **0:00 - 0:45 (The Reality):** Introduce *Ramesh from Sitamarhi* who scored 92% in 12th board exams but his family's annual income is ₹1.2 Lakh. He was eligible for the ₹2,00,000 Reliance Foundation grant, but confusing English PDFs and a 1-year expired income certificate caused his form to be rejected. This happens to 64% of deserving candidates across Bharat.
- **0:45 - 2:00 (Live Product Demo):**
  1. Show PathBridge filtering ₹6.4 Lakhs in matched grants for Ramesh in 1 second.
  2. Click **"Plain Rules"** to show the simplified explanation and common rejection traps.
  3. Run the **AI Document Pre-Check** on a sample document to catch expiration before final submission.
  4. Demonstrate the **Vernacular SOP Drafter** transforming a raw Hindi story into a formal scholarship letter.
- **2:00 - 3:00 (Sustainability & Impact):**
  - PathBridge is 100% free for students.
  - Institutional SaaS subscriptions for rural colleges & NGOs cover platform sustainability while driving CSR transparency.

---

## 📄 License
Distributed under the MIT License. See `LICENSE` for more information.
