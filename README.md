# 🛡️ AI Scam Shield — Frontend Application

**AI Scam Shield** is a bilingual (**Bangla & English**) web-based cybersecurity awareness and scam detection platform designed specifically for students, elderly users, and general citizens in Bangladesh. Built with **React.js** and **Tailwind CSS**, this frontend application transforms our Week 05 UI/UX blueprint into a responsive, accessible, and interactive user interface.

---

## 🎯 Project Objectives
- Translate approved Week 05 UI/UX wireframes into a modular, responsive **React.js** frontend.
- Provide seamless bilingual navigation (**English / বাংলা**) with clear visual hierarchy for users of all age groups.
- Implement real-time client-side **form validation**, loading states, and actionable user feedback.
- Structure a scalable frontend architecture prepared for REST API and JWT authentication integration.

---

## ✨ Implemented Pages & Core Features

1. **🏠 Landing / Home Page**
   - Clean top navigation bar with brand identity (*"Awareness is your strongest shield"*) and instant **EN / BN** language toggle.
   - High-contrast hero banner (*"Check it before you trust it."*) with quick-start actions, feature overview cards, and a 3-step *"How it works"* guide.

2. **🔐 Authentication (Registration & Login)**
   - Role-based signup and login workspace supporting **General User** and **Administrator** roles.
   - Real-time input validation (required fields, email format verification, minimum 8-character password enforcement) with clear inline error and success alerts.

3. **🔍 AI Scam Checker (Main Feature)**
   - Supports suspicious messages, links, and phone numbers written in **Bangla, English, and Banglish**.
   - Displays a comprehensive **Scan Result Card** featuring a color-coded risk verdict (**Safe / Suspicious / Scam** with percentage risk score), detected **Red Flags**, **Recommended Actions**, and an official **bKash / Nagad verification notice**.

4. **📷 Screenshot Upload (OCR Module)**
   - Allows users to upload screenshots of suspicious SMS or social media messages (`PNG`, `JPG`).
   - Provides an editable **Extracted Text** preview box before submitting for scam risk analysis.

5. **🤖 AI Scam Trainer (Interactive Role-Play)**
   - Scenario-based fraud simulation covering realistic Bangladeshi scam tactics (*Fake bKash Agent*, *Prize Message*, *Fake Job Offer*, and *Fake Customer Care*).
   - Interactive chat interface where users practice safe responses and receive an end-of-session **Feedback & Performance Score**.

6. **📊 Personal User Dashboard**
   - Tracks user engagement with summary metric cards (**Total Scans**, **Scams Detected**, **Trainer Score**), an awareness progress chart, and recent scan/training history logs.

7. **📢 Scam Report System**
   - Community-driven submission form allowing users to report newly encountered scam numbers, links, or messages for administrator review.

8. **📚 Scam Prevention Library**
   - Categorized educational resource hub featuring short, easy-to-read guides on spotting fake mobile banking calls, phishing links, and fraudulent job offers.

9. **🛠️ Restricted Admin Panel**
   - Administrative control interface displaying platform overview statistics, a moderation queue to **Approve / Reject** reported scams, and tools to manage AI training scenarios.

---

## 💻 Frontend Technology Stack
- **Framework:** React.js (with TypeScript & Vite)
- **Styling & Responsive Design:** Tailwind CSS (Mobile, Tablet & Desktop compatible)
- **API & State Architecture:** Modular component structure prepared for Axios REST API & JWT session integration
- **Version Control:** Git & GitHub

---

## 📂 Project Folder Structure
```text
Scam-Shield/
├── src/
│   ├── App.tsx          # Main application with 9 interactive module views & validation
│   ├── main.tsx         # React DOM entry point
│   ├── index.css        # Tailwind CSS & custom theme styles
│   └── vite-env.d.ts    # TypeScript environment declarations
├── index.html           # Root HTML template
├── package.json         # Project dependencies & scripts
├── tsconfig.json        # TypeScript configuration
├── vite.config.ts       # Vite bundler configuration
└── README.md            # Project documentation
```

---

## ⚙️ How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd Scam-Shield
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```

4. **Open in browser:** Visit the local URL shown in the terminal (e.g., `http://localhost:5173` or `http://localhost:8443`).
