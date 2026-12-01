<p align="center">
  <img src="imagens/banner.png" alt="Ombuds Channel: Contact Us · Hidraup" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black">
  <img src="https://img.shields.io/badge/Google%20Apps%20Script-4285F4?style=for-the-badge&logo=google&logoColor=white">
  <img src="https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white">
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white">
</p>
<p align="center">
  <img src="https://img.shields.io/badge/OWASP%20ZAP-0%20high%20findings-00549E?style=for-the-badge&logo=owasp&logoColor=white">
  <img src="https://img.shields.io/badge/Mozilla%20Observatory-A%2B-brightgreen?style=for-the-badge&logo=mozilla&logoColor=white">
  <img src="https://img.shields.io/badge/SSL%20Labs-A%2B-brightgreen?style=for-the-badge&logo=letsencrypt&logoColor=white">
  <img src="https://img.shields.io/badge/cost-R$%200-success?style=for-the-badge">
</p>

<p align="center">
  <b>Hidraup Serviços Hidráulicos e Pneumáticos' digital ombuds channel (Betim/MG, Brazil).</b><br>
  Employees and customers point their camera at a QR code and, in under 1 minute, send an <b>Improvement</b>, a <b>Complaint</b> or a <b>Report</b> straight to the leadership, with optional anonymity.
</p>

> 🔐 **Showcase repository.** It only presents the project. No source code, no system link, no files to download.

---

## 📊 Numbers

| ⚡ Submission | 💸 Cost | 🛡️ Security | 🐞 High vulnerabilities | 📱 Screens |
|:---:|:---:|:---:|:---:|:---:|
| **< 1 min** | **R$ 0** | **A+** | **0** | **320px → desktop** |

---

## 🎯 The problem

Suggestions, complaints and reports got lost along the way or were never made at all. There was no **simple, fast and safe** channel for anyone to speak to the leadership **without fear of being exposed**.

## 🚀 The solution

| | Highlight |
|:---:|---|
| 📷 | **QR code → page on the phone.** No app, no login, no sign-up |
| 🗂️ | **3 categories:** Improvement, Complaint and Report |
| 🕶️ | **Optional anonymity:** identifying yourself is not required |
| 🔖 | **Unique, random reference number**, with a copy button and a way to **check the leadership's answer** |
| 📨 | **Immediate delivery:** anti-spam e-mail to the ombuds inbox and a record in a private spreadsheet |
| 📅 | **Automatic monthly summary** on the 1st of every month |
| ⚖️ | **LGPD (data protection) notice** and a **no-retaliation commitment** |
| 💬 | Floating shortcuts to the company's **WhatsApp**, **phone** and **website** |

<p align="center">
  <img src="imagens/pagina-celular.jpg" alt="Ombuds page on a phone" width="300">
</p>

---

## 🧠 How it works behind the scenes

```mermaid
flowchart LR
    A[📱 Phone] -->|point the camera| B[🔳 QR code]
    B --> C[🌐 Static page<br/>Vercel + strict CSP]
    C -->|POST HTTPS| D[⚙️ Google Apps Script<br/>dedicated ombuds account]
    D --> E{🛡️ Validation<br/>honeypot · 10k limit · rate limit}
    E -->|rejected| X[⛔ Blocked]
    E -->|ok| F[🔖 Random reference]
    F --> G[(📊 Private<br/>Google Sheets)]
    F --> H[📨 Anti-spam e-mail<br/>to the ombuds inbox]
    F --> I[✅ Thank-you screen<br/>with the reference]
    J[⏰ Monthly trigger] -->|every 1st| K[📈 Month summary]
    G --> K
```

```mermaid
sequenceDiagram
    autonumber
    actor P as Person
    participant W as Page (Vercel)
    participant S as Apps Script
    participant DB as Private sheet
    participant M as Ombuds e-mail
    P->>W: Scans the QR code and writes the message
    W->>S: Sends (HTTPS)
    S->>S: Validates honeypot, size and rate limit
    S->>DB: Stores with a random reference
    S->>M: Notifies the leadership
    S-->>W: Confirms the submission
    W-->>P: Thank you! Your reference is HDP-...
    P->>W: Later, checks the reference
    W->>S: Lookup (with attempt limit)
    S-->>W: Only the leadership's answer, never the message
```

---

## 🛠️ Languages and technologies

| Layer | Technology |
|---|---|
| 🎨 **Front-end** | HTML5, CSS3 and vanilla JavaScript (no frameworks), **Liquid Glass** look |
| ⚙️ **Back-end** | Google Apps Script (JavaScript) on a dedicated ombuds account |
| 🗄️ **Data** | Private Google Sheets, with reference number and answer column |
| ☁️ **Hosting** | Vercel, with security headers (CSP, HSTS preload, Permissions-Policy) |
| 🖨️ **Poster** | Python + Pillow (PIL) to generate the A4 at 300 dpi and pyzbar to validate the QR |
| 🔍 **Security** | Bash + OWASP ZAP, Mozilla Observatory, SSL Labs and Playwright tests |

## 🎨 Design

- Hidraup brand colors (navy, blue and red)
- **Raup**, the Hidraup mascot, and the **ISO 9001** and **ISO 14001** seals at the top
- Measured contrast of **4.5:1 or higher** on all text (WCAG AA standard)
- Mobile-first, tested from 320px up to desktop

---

## 🔒 Security (real tests, 11/19/2026)

| Check | Result |
|---|:---:|
| Mozilla Observatory | 🟢 **A+** (120 points, 12/12) |
| SSL Labs (TLS) | 🟢 **A+ / A** |
| OWASP ZAP 2.17 (passive scan) | 🟢 **0 high findings** |
| Code injection (XSS) in the form | 🟢 Turned into inert text |
| Giant message (10,001 characters) | 🟢 Rejected on the server |
| Spam bots (honeypot) | 🟢 Rejected |
| Reference lookup | 🟢 Attempt limit against brute force |

<p align="center">
  <img src="imagens/varredura-seguranca.png" alt="Security scan summary" width="850">
</p>

---

## 📦 Deliverables

1. 🌐 **Ombuds page** live and working
2. 🖨️ **A4 poster** for printing, with QR code (hidden in this showcase)
3. 📽️ **Presentation** for the company's partners and managers

<p align="center">
  <img src="imagens/cartaz.png" alt="A4 poster (QR code hidden)" width="400">
  &nbsp;&nbsp;
  <img src="imagens/apresentacao-capa.jpg" alt="Presentation cover" width="520">
</p>

---

## 👤 Author

<p align="center">
  <b>Conceived and developed by Fábio Henrique (Fabin)</b><br>
  A project built for Hidraup<br>
  Development assisted by artificial intelligence<br>
  <sub>Betim/MG, Brazil · 2026</sub>
</p>
