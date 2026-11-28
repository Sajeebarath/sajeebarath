<h1 align="center">👋 Hi, I'm Sajeebarath Suntharalingam</h1>

<p align="center">
  <strong>Cyber Security Undergraduate at SLIIT · Sri Lanka</strong><br>
  Application Security · Network Defence · Digital Forensics
</p>

<p align="center">
  <a href="https://sajeebarath.github.io/portfolio/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/sajeebarath-suntharalingam-103887216">LinkedIn</a> ·
  <a href="mailto:sajeebarathsuntharalingam@gmail.com">Email</a>
</p>

## 👨‍💻 About Me

I’m a Cyber Security undergraduate at SLIIT seeking an internship in Sri Lanka.
I enjoy investigating what happened in a packet capture, tracing a security issue
back to its code, and testing whether a fix works.

My academic projects have taken me from securing login sessions in a web application
to designing forensic challenges for a six-stage CTF.

## 🛠️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,python,c,cpp,r,spring,react,maven,mysql,mongodb,git,github,docker,githubactions&perline=7" alt="Java, Python, C, C++, R, Spring, React, Maven, MySQL, MongoDB, Git, GitHub, Docker and GitHub Actions">
</p>

| Area | Technologies I've worked with |
| --- | --- |
| Programming languages | Java, Python, C, C++, R |
| Frameworks & build tools | Spring Boot, React, Apache Maven |
| Databases | MySQL, MongoDB |
| Version control & collaboration | Git, GitHub |
| Containers & automation | Docker, GitHub Actions |
| Network security & analysis | Cisco Packet Tracer, Wireshark, Nmap |
| Application security | Semgrep, session management, bcrypt password hashing |
| Machine learning | Data preprocessing, Principal Component Analysis (PCA) |

## 🚀 Featured Projects

### 🔐 Vaultline — Secure File-Sharing Portal

I built Vaultline to give file owners control over who can download a document and for how long. The backend checks access on every download, so an expired or revoked share also blocks requests made with a previously copied link.

**Features**

- Share PDFs and PNGs with a registered recipient and set an expiry time.
- Review a file’s activity history to see who received access, whose download was authorized, and when access was revoked.
- Verify download permissions with six automated tests covering owners, active recipients, unrelated users, expired shares, revoked shares, and signed-out visitors.

**Tech Stack**

`Java` `Spring Boot` `Spring Security` `React` `TypeScript` `PostgreSQL` `Flyway` `Docker Compose` `JUnit`

🔗 [View Vaultline on GitHub](https://github.com/Sajeebarath/vaultline)

---

### 🛡️ Mini SOC Login Monitor

I built a security monitoring dashboard that turns login events into alerts. An analyst can open an alert, trace it back to the events that triggered it, and record an investigation decision.

**Features**

- Import login events from CSV and explore them in the dashboard.
- Review each alert’s event timeline and save investigation notes and decisions separately for each case.
- Compare detection thresholds on the same dataset to see how changing a rule affects which login patterns trigger alerts.

**Tech Stack**

`Python` `React` `JavaScript`

🔗 [View Mini SOC Login Monitor on GitHub](https://github.com/Sajeebarath/mini-soc-login-monitor)

---

### 🔐 OWASP NodeGoat — Application Security & DevSecOps

Our team used OWASP NodeGoat to investigate vulnerabilities in a training web application.

**My contribution**

- Updated the login flow to issue a fresh session ID after authentication.
- Changed account creation to store salted bcrypt password hashes.
- Retested login behaviour and compared Semgrep findings before and after remediation.

**Tech stack:** `Node.js` `Express` `MongoDB` `bcrypt` `Semgrep` `GitHub Actions`

[View the NodeGoat team repository](https://github.com/prabhawathi-b/ie3142-devsecops-nodegoat)

### 🌐 Banking Network Security — Access Control Testing

Our team modelled a banking network with guest, branch, core banking and payment-partner segments.

**My contribution**

- Configured extended access control lists to restrict guest and branch access to the simulated payment partner.
- Verified the guest restriction with a before-and-after ping test. The guest PC received four replies before the change and zero afterwards.
- Configured Dynamic ARP Inspection on the core banking VLAN and checked that legitimate traffic still passed.

**Tools & concepts:** `Cisco Packet Tracer` `VLANs` `Extended ACLs` `Dynamic ARP Inspection`

[View the before-and-after test evidence in my portfolio](https://sajeebarath.github.io/portfolio/#projects)

### 🔎 CipherNest CTF — Digital Forensics & Network Analysis

Our team built a six-stage capture-the-flag challenge. I developed the two stages
where participants investigate evidence from a simulated incident.

**My contribution**

- **Stage 4 · Buried Logs** — Designed a forensic challenge around recovering deleted evidence from a binary file.
- **Stage 5 · Whispers on the Wire** — Designed a Wireshark challenge where participants identify credentials transmitted in cleartext in an FTP capture.

**Tools & concepts:** `Wireshark` `FTP` `Packet Analysis` `Digital Forensics` `Docker`

[View the CipherNest team repository](https://github.com/prabhawathi-b/CipherNest_CTFbox)

### 🍄 Mushroom Data Analysis — Machine Learning

Our team explored the UCI Secondary Mushroom Dataset and prepared its features
for classifying mushrooms as edible or poisonous.

**My contribution**

- Applied Principal Component Analysis (PCA) to reduce the dimensionality of the preprocessed data.
- Examined explained variance and visualised the samples using the first two principal components.

**Tech stack:** `Python` `Jupyter Notebook` `scikit-learn` `PCA`

[View the machine learning team repository](https://github.com/IT24103888/2025-Y2-S1-MLB-B1G1-09)

---
## 📚 Diplomas & Courses

- ✅ **Introduction to Cybersecurity** — Cisco · Online course
- ✅ **Diploma in Information Technology** — IDM Eastern Campus, Batticaloa
- ✅ **Diploma in English** — IDM Eastern Campus, Batticaloa

---
## 📬 Connect With Me

<p align="center">
  <a href="https://github.com/Sajeebarath"><img src="https://img.shields.io/badge/GitHub-Sajeebarath-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub profile"></a>
  <a href="https://www.linkedin.com/in/sajeebarath-suntharalingam-103887216"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge" alt="Connect on LinkedIn"></a>
  <a href="mailto:sajeebarathsuntharalingam@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Sajeebarath"></a>
  <a href="https://sajeebarath.github.io/portfolio/"><img src="https://img.shields.io/badge/Portfolio-View_projects-187B66?style=for-the-badge" alt="View my portfolio"></a>
</p>

---

<h3 align="center">⭐ Thanks for visiting my profile ⭐</h3>
<p align="center"><em>“My favourite question after a security fix is: how can I test it?”</em></p>
