<div align="center">
  <img src="https://img.icons8.com/?size=512&id=x2z1Xz5Zl5nF&format=png" alt="CyberShield Logo" width="120" />
  <h1>Adaptive Security Posture Analyzer</h1>
  <p><b>Next-Generation Security Intelligence & Risk Profiling Platform</b></p>
  
  [![React 19](https://img.shields.io/badge/React-19-blue.svg?style=for-the-badge&logo=react)](https://reactjs.org/)
  [![Node.js](https://img.shields.io/badge/Node.js-Backend-success.svg?style=for-the-badge&logo=nodedotjs)](https://nodejs.org/)
  [![SQLite](https://img.shields.io/badge/SQLite-Embedded-003B57.svg?style=for-the-badge&logo=sqlite)](https://sqlite.org/)
  [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
</div>

<br/>

## 🛡️ Beyond Checklists: Why This Exists

Most security assessment tools in the market today are glorified spreadsheets. They ask generic yes/no questions, output a static score, and provide generic advice like "use strong passwords." 

**The Adaptive Security Posture Analyzer is different.** It is built to think like a security engineer. 

Instead of treating security controls in isolation, it understands **compound risk**. It detects when users lie or contradict themselves. It knows that advice given to a student should be fundamentally different from advice given to an enterprise handling medical records. It maps technical failures directly to international regulatory penalties.

It doesn't just tell you what's wrong; it generates **Attack Narratives** explaining exactly how an adversary will exploit the gaps in your specific configuration.

---

## 🧠 The Intelligence Engines (Under the Hood)

The core of the application is powered by five interconnected intelligence engines, making it significantly more advanced than standard open-source scanners:

### 1. Multiplicative Risk Engine (Compound Failure Detection)
Traditional tools add or subtract points. This engine uses **multiplicative decay**. If you have no authentication, it doesn't matter how good your database encryption is—your security collapses. The engine mathematically models "exploit chains."
* *Example:* `No MFA` (0.8 multiplier) + `No Brute Force Protection` (0.7 multiplier) triggers an **Auth Collapse Penalty**, dropping the final score exponentially.

### 2. Contradiction & Confidence Engine
Security assessments rely on self-reporting, which is notoriously inaccurate. The Confidence Engine cross-references answers to detect logical contradictions.
* *Example:* If a user claims to have "Elite Compliance" but later admits to storing passwords in plain text, the engine detects the contradiction, flags the user, and drastically reduces the **Assessment Confidence Score**.

### 3. Context-Aware Compliance Engine (Hard-Stop Logic)
The system maps technical risk factors directly to **GDPR, PCI-DSS, and HIPAA** requirements. Unlike other tools that give a "Partial Pass," this engine implements **Hard Stops**.
* *Example:* A web app handling health data (HIPAA) over unencrypted HTTP instantly receives a 0% compliance score and triggers a Maximum Potential Penalty warning, regardless of how many other controls are met.

### 4. Adaptive Recommendation Engine (Persona Filtering)
Beginners shouldn't be told to implement Zero Trust Network Access (ZTNA). Enterprises shouldn't be told to "use a password manager." The Recommendation engine dynamically filters the 450+ line Remediation Bank based on the user's declared tech maturity.
* *Enterprise/Advanced mode unlocks "Elite Hardening" tasks (SBOMs, Canary Tokens, eBPF).*

### 5. Threat Narrative Generator
When the system detects a chain of vulnerabilities, it synthesizes an **Attack Narrative** to explain the real-world risk.
* *Example:* Detects `Plaintext Passwords` + `No MFA` → Generates narrative: *"Attacker extracts plaintext password table via SQLi, then uses credentials to log directly into administrative accounts without MFA barriers."*

---

## ✨ Key Features

* **Dynamic Questionnaires:** Questions change dynamically based on the target asset (Web App, API, Cloud, Local Network) and user role.
* **Temporal Risk Decay:** If the last security audit was >12 months ago, the engine automatically degrades the governance score.
* **Exposure-Aware Weighting:** Publicly exposed internet assets receive a 1.3x risk penalty compared to internal networks.
* **Interactive Results Dashboard:** Real-time generation of Executive Summaries, Security Domain Radar Charts, and Prioritized Remediation Roadmaps.
* **PDF Exportation:** One-click export of the entire security posture report for stakeholders.
* **Embedded Documentation:** Built-in Guide page explaining risk levels, scores, and compliance metrics to non-technical users.

---

## 🏗️ Technical Architecture

* **Frontend**: React 19, Vite, React Router DOM v6, Zustand (State Management), Framer Motion (Animations), Recharts (Data Visualization), Lucide React (Iconography).
* **Backend**: Node.js, Express.js.
* **Database**: SQLite3 (Embedded, zero-config setup).
* **Authentication**: JWT (JSON Web Tokens) & bcryptjs for secure password hashing.
* **Validation**: Extensive Python-based test suite (`generate_advanced_test_cases.py`) running thousands of simulated user profiles to ensure mathematical stability in the scoring engines.

---

## 🚀 Quick Start / Installation

Getting the platform running locally takes less than a minute.

### Prerequisites
* Node.js (v18 or higher)
* Git

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/riyann-eh/adaptive-security-analyzer.git
   cd adaptive-security-analyzer
   ```

2. **Install Backend Dependencies & Start Server**
   ```bash
   cd server
   npm install
   npm run dev
   ```
   *(The server runs on `http://localhost:5000` and automatically initializes the SQLite database).*

3. **Install Frontend Dependencies & Start Client (Open a new terminal)**
   ```bash
   cd client
   npm install
   npm run dev
   ```
   *(The client runs on `http://localhost:5173`).*

4. **Access the Application**
   Open your browser and navigate to `http://localhost:5173`. Create an account and run your first assessment!


---

## 📝 License

Distributed under the MIT License. See `LICENSE` for more information.

---
<div align="center">
  <i>"Security is not a checklist. It's an adaptive mindset."</i>
</div>
