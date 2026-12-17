# CV_IT_KKEEY: Enterprise IT Administration & IAM Engineering

<div align="center">
  <img src="https://it.kkeey.dev/assets/avatar.jpg" alt="Kevin Kuck" width="140" style="border-radius:50%">
  <h3>Kevin Kuck — IT Support, Systems Administration & IAM</h3>
  
  [![Live Demo](https://img.shields.io/badge/Live_Portfolio-CV__IT__KKEEY-1a5fa8?style=for-the-badge&logo=github&logoColor=white)](https://it.kkeey.dev/)
  [![Website languages](https://img.shields.io/badge/Website-DE_%C2%B7_EN_%C2%B7_FR_%C2%B7_UK_%C2%B7_PL-00E5FF?style=for-the-badge)](https://it.kkeey.dev/)
  [![Framework: KKI Glass](https://img.shields.io/badge/Framework-KKI_Liquid_Glass-FF7A00?style=for-the-badge)]()
  [![Bewerbungsmappe](https://img.shields.io/badge/Bewerbungsmappe-PDF-34A853?style=for-the-badge)](https://it.kkeey.dev/assets/Kevin_Kuck_Bewerbungsmappe_IT.pdf?v=20261217c)
</div>

---

## 🇩🇪 Deutsch

### Über dieses Repository
Über 14 Jahre war ich bei **BAUHAUS** tätig, zunächst in Ausbildung und Verkauf, später in der Warenwirtschaft und der IT-Betreuung vor Ort. Von Dezember 2025 bis Mai 2026 arbeitete ich bei den **Johanniter Bundes-IT Services** als Junior IT-Support Agent im internen Helpdesk und übernahm Aufgaben der IT-Systemadministration.

### Kernkompetenzen & Schwerpunkte
- 🔐 **Identity & Access Management (IAM)** – Ich verwaltete Konten, Gruppen und Gruppenrichtlinien in einer bundesweiten Active-Directory-Umgebung mit rund 90.000 Objekten. Zugriffsrechte vergab ich nach Freigabe. Meine Entra-ID-Kenntnisse habe ich in einem Grundkurs vertieft.
- 🖥️ **Digitale Arbeitsplätze** – Ich koordinierte Windows-11-Migrationen mit den Landesverbänden und setzte sie mit DeskCenter um. Bei Citrix-Störungen analysierte ich Fehler mit Citrix Director.
- ⚡ **Automatisierung** – Mit PowerShell und Python automatisierte ich wiederkehrende IT-Aufgaben. Eigene Projekte dokumentiere ich im [Entwicklungsportfolio](https://kkeey.dev/).
- 🛡️ **Datensicherheit und Support** – Laut Arbeitszeugnis war ich in einem KRITIS-relevanten Umfeld tätig. Ich dokumentierte Störungen und Lösungswege nach ITIL in OmniTracker und pflegte die Wissensdatenbank.
- 📧 **Exchange** – Im Exchange Admin Center betreute ich Postfächer, Berechtigungen und Verteiler.

---

## 🇬🇧 English

### Overview
I spent more than 14 years at **BAUHAUS**, starting with a retail apprenticeship and sales, then moving into inventory management and on-site IT support. From December 2025 to May 2026, I worked as a Junior IT Support Agent on the internal help desk at **Johanniter Bundes-IT Services**, with responsibilities in systems administration.

### Core Technical Focus
- 🔐 **Identity & access management (IAM)** – I managed accounts, groups and Group Policy in a nationwide Active Directory environment with around 90,000 objects. I granted access after approval and completed a foundational course in Microsoft Entra ID.
- 🖥️ **Digital workplace** – I coordinated Windows 11 migrations with regional teams, deployed the upgrade using DeskCenter and diagnosed Citrix issues with Citrix Director.
- ⚡ **Automation** – I used PowerShell and Python to automate recurring IT tasks. My [development portfolio](https://kkeey.dev/) documents my personal projects.
- 🛡️ **Data security and support** – My employment reference describes the environment as relevant to critical infrastructure (KRITIS). I documented incidents and solutions in OmniTracker following ITIL practices and maintained the knowledge base.
- 📧 **Exchange** – I managed mailboxes, permissions and distribution lists in the Exchange Admin Center.

---

## 🏗 Systemarchitektur / System Architecture

```mermaid
graph TD
    subgraph Client["🖥️ Client Browser"]
        UI["KKI IT Professional UI"]
        LANG["Website languages · DE / EN / FR / UK / PL"]
        THEME["Light / Dark Theme Switch"]
    end
    
    subgraph Host["🔴 Hosting & Delivery"]
        GH["GitHub Pages (CDN & SSL)"]
        ASSETS["Static Assets (HTML / CSS / WebP)"]
    end

    subgraph Service["⚡ Serverless Services"]
        W3F["Web3Forms API"]
        MAIL["hello@kkeey.dev"]
    end

    UI --> GH
    GH --> ASSETS
    UI --> LANG & THEME
    UI -->|Contact Inquiry| W3F --> MAIL
```

---

## 🛠 Local Development & Testing

```bash
# 1. Repository klonen / Clone repo
git clone https://github.com/KKEEY92/CV_IT_KKEEY.git
cd CV_IT_KKEEY

# 2. Lokalen Webserver starten / Start local webserver
python3 -m http.server 3000

# 3. Im Browser öffnen / Open in browser
# http://localhost:3000
```

---

## 💼 Kontakt / Contact

Ich suche ab sofort eine langfristige Vollzeitstelle in der internen IT, bevorzugt hybrid oder remote.

I’m available immediately for a permanent, full-time role in an in-house IT team, preferably hybrid or remote.

- 🌐 **Live Portfolio:** [it.kkeey.dev/](https://it.kkeey.dev/)
- 👔 **LinkedIn:** [linkedin.com/in/kevin-kuck-it/](https://www.linkedin.com/in/kevin-kuck-it/)
- 🦊 **GitLab:** [gitlab.com/KKEEY92](https://gitlab.com/KKEEY92)
- 🐙 **GitHub:** [github.com/KKEEY92](https://github.com/KKEEY92)

---
&copy; 2026 Kevin Kuck. All rights reserved. / Alle Rechte vorbehalten.
