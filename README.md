# Fresher Placement Coach

A zero-backend, single-file web app that helps freshers prepare for campus and off-campus placements for **any role** — with structured roadmaps, daily study queues, spaced-repetition coding/SQL practice, and an optional **Anthropic Claude API** integration for AI coaching.

> **No server, no build step, no sign-up.** Open `Fresher Placement Coach.html` in any modern browser and start preparing.

---

## Supported Roles

Pick a built-in role track or define **any custom role**:

- **Software Engineer (SDE / Backend / Full-Stack)** — Programming, DSA, CS fundamentals, REST APIs, Docker, System Design
- **Frontend / UI Developer** — HTML/CSS, JavaScript/TypeScript, React, REST APIs, Testing, CI/CD
- **Data Scientist / ML Engineer** — Python, SQL, Statistics, Pandas/NumPy, ML, Deep Learning & NLP
- **Data / Business Analyst** — Excel, SQL, Power BI/Tableau, Statistics, Product Metrics & Guesstimates
- **Cloud / DevOps / SRE** — Linux, Networking, AWS/Azure/GCP, Docker, Kubernetes, Terraform, CI/CD, Monitoring
- **Cybersecurity / Network Engineer** — Networking, Firewalls/VPN, Wireshark, OWASP Web Security, SOC & Incident Response
- **QA / SDET (Test Automation)** — Java/Python, Test Design, Postman, Selenium/Playwright, CI/CD
- **Product Manager / Associate PM** — Product Thinking, PRDs, Metrics & A/B Testing, SQL, Guesstimates
- **Custom Role (Any Role)** — Type any target role (e.g., *Embedded Systems Engineer*, *Android Developer*, *Salesforce Developer*) and click **Ask Claude to generate a roadmap** to build a tailored multi-stage plan.

---

## Quick Start

1. **Open the app**
   - Double-click `Fresher Placement Coach.html` to open it directly in Chrome, Edge, Firefox, or Safari.
   - Or serve it locally if you prefer:
     ```bash
     python3 -m http.server 8080
     ```
     Then visit `http://localhost:8080/Fresher%20Placement%20Coach.html`.

2. **Choose your role & pace**
   - On the **Today** tab (or **Setup** tab), select your target role, preferred coding language(s), and daily study pace (**Light**, **Normal**, or **Heavy**).

3. **Connect Claude AI (Optional, Recommended)**
   - All checklists, roadmaps, and problem trackers work **100% offline** without an API key.
   - To unlock AI features (*What should I study next?*, *Job Description Analyzer*, *Resume Scorer*, *Mock Interviewer*, *DSA/SQL Coach*, and *Ask Claude*), add your Anthropic API key in **Setup → Claude API Settings**.

---

## Setting Up the Claude API

1. Go to the [Anthropic Console](https://console.anthropic.com/) and create an API key (`sk-ant-...`).
2. In the app, open the **Setup** tab → **2. Claude API Settings**.
3. Paste your **Anthropic API Key** and select your preferred model (default: **Claude Sonnet 4**; or choose **Claude 3.5 Haiku** for faster/lower-cost responses).
4. Click **Test API Connection** to verify it works.

### Privacy & Security Note
- Your API key and all study progress are stored **only in your browser's `localStorage`** (`fpc1`).
- Requests are sent directly from your browser to `https://api.anthropic.com/v1/messages` using Anthropic's `anthropic-dangerous-direct-browser-access: true` header.
- Do not enter a personal API key on a shared or public computer (or click **Clear API Key** when done).

---

## How to Use Each Tab

### 1. Today
- **Study topics**: Automatically shows the next subtopics from your role's roadmap based on your daily pace. Tick them off as you finish.
- **Practice problems**: Shows coding/SQL problems to solve on LeetCode with checkboxes for your chosen language(s).
- **Redo due today**: Uses spaced repetition (**1, 3, 7, 21, and 45 days**) to bring back solved problems so you retain patterns.
- **What should I study next?**: Click **Ask Claude what to study next** (with an optional prompt like *"I have an interview in 10 days"* or *"Weak in system design"*). Claude reviews your role, completed topics, resume, and target jobs, then recommends prioritized next steps that you can add directly to your Roadmap.

### 2. Roadmap
- View all stages and subtopics for your selected role, with estimated hours and planned day numbers.
- Click **I already know this** to mark an entire topic complete, or add your own custom topics at the bottom.
- If using a **Custom Role**, click **Ask Claude to generate roadmap** to auto-create stages and subtopics for that role.

### 3. Practice
- Curated LeetCode & SQL problem bank grouped by pattern (Arrays, Trees, Graphs, DP, SQL, etc.).
- Expand **Import already-solved LeetCode problem numbers** to paste comma-separated problem IDs (e.g., `1, 15, 20, 53, 121`).
- Expand **Stuck? Ask the DSA & SQL Coach** to get progressive hints, code reviews, language translations, or pattern explanations.

### 4. Career
- **Analyze a job**: Paste any job description. Claude explains it in plain language, lists what you can skip as a fresher, maps required skills to your roadmap, and lets you add daily practice tasks to **Today**.
- **Check my resume**: Paste your resume text (or upload a `.txt`/`.md` file) to get a 0–100 score, keyword gap analysis, actionable fixes, and bullet rewrites.
- **Mock interview**: Practice role-specific or job-specific interviews (**Mixed**, **Technical**, **HR**, or role-specific scenario rounds) with per-answer scoring, model answers, voice dictation (in supported browsers), and a final report. You can also generate **Standard answers** (*Tell me about yourself*, *Why this role*, etc.).

### 5. Ask Claude
- A role-aware tutor chat where you can ask about any concept, project idea, or study decision. Claude automatically sees your target role and current progress.

### 6. Setup
- Switch target roles or coding languages anytime.
- Configure your **Claude API Key** and model.
- Fill in your **Candidate Profile** (name, degree/branch, CGPA, graduation year, projects/internships) for more accurate AI feedback.
- **Export / Import Progress (JSON)** to back up your data or move it to another browser/device.

---

## Tech Stack

- **Frontend**: Vanilla HTML, CSS, and JavaScript (single self-contained file, zero dependencies)
- **Persistence**: Browser `localStorage` + JSON Export/Import
- **AI**: Direct browser integration with Anthropic Messages API (`/v1/messages`) + optional Claude Artifacts bridge (`window.claude.use`)
- **Voice Input**: Browser Web Speech API (`SpeechRecognition` / `webkitSpeechRecognition`)
