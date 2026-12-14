<p align="center">
  <img src=".github/readme/banner.svg" alt="TEKTON Web Vulnerability Scanner" width="100%"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQLite-better--sqlite3-003B57?style=for-the-badge&logo=sqlite&logoColor=white"/>
  <img src="https://img.shields.io/badge/Tailwind-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white"/>
  <img src="https://img.shields.io/badge/Azure-Terraform-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white"/>
</p>

<p align="center">
  <a href="#-aperçu">Aperçu</a> •
  <a href="#-modules-de-détection">Modules</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-api-rest">API</a> •
  <a href="#-installation">Installation</a> •
  <a href="#%EF%B8%8F-usage-éthique">Éthique</a>
</p>

---

## 🛡️ Le projet

**TEKTON** est une plateforme qui **détecte automatiquement les failles de sécurité** des applications web. Il suffit de saisir une URL : TEKTON cartographie les services exposés, identifie les technologies utilisées, puis teste les vulnérabilités les plus critiques (**XSS**, **injections SQL**…), avec un suivi du scan en temps réel.

> 🎓 Projet académique, **Master 2 Cloud Computing**, réalisé en équipe de 5.

<p align="center">
  <img src=".github/readme/tour.gif" alt="Visite animée de TEKTON" width="92%"/>
</p>

## 🖼️ Aperçu

<table>
  <tr>
    <td width="50%"><img src=".github/readme/shot-1.png" alt="Accueil"/><p align="center"><b>Accueil</b></p></td>
    <td width="50%"><img src=".github/readme/shot-2.png" alt="Offres"/><p align="center"><b>Offres et jetons de scan</b></p></td>
  </tr>
  <tr>
    <td><img src=".github/readme/shot-3.png" alt="Connexion"/><p align="center"><b>Connexion</b></p></td>
    <td><img src=".github/readme/shot-4.png" alt="Inscription"/><p align="center"><b>Inscription</b></p></td>
  </tr>
</table>

## 🔍 Modules de détection

| | Module | Ce qu'il fait |
|:-:|---|---|
| 🌐 | **Port Scanner** | Scanne les ports TCP courants (21, 22, 80, 443, 3306…) avec repli sur `nmap` |
| 🧬 | **Technology Detector** | Identifie serveurs, frameworks, langages et CMS (en-têtes HTTP et HTML) |
| 💉 | **XSS Scanner** | Injecte des payloads dans les paramètres et formulaires |
| 🗄️ | **SQLi Scanner** | Détecte les injections SQL (erreurs MySQL, PostgreSQL, MSSQL et time-based) |
| 🔐 | **Security Headers** | Audite les en-têtes de sécurité HTTP |
| 🕵️ | **Sensitive Files** | Recherche les fichiers sensibles et cachés exposés |
| 🔑 | **Auth & Access** | Vérifie les contrôles d'authentification et d'accès |

Le scan d'une cible volontairement vulnérable (`testphp.vulnweb.com`) détecte par exemple un **XSS réfléchi (HIGH)** et une **injection SQL (CRITICAL)**.

## 🏗️ Architecture

```mermaid
flowchart LR
    UI[🖥️ Interface Next.js] -->|POST /api/scan| API[⚙️ API Routes]
    API --> ORC[🧠 Orchestrateur de scan]
    ORC --> P[🌐 Ports]
    ORC --> T[🧬 Technologies]
    ORC --> X[💉 XSS]
    ORC --> S[🗄️ SQLi]
    ORC --> H[🔐 Headers & fichiers]
    ORC --> DB[(SQLite)]
    UI -->|GET /api/scan/:id| API
```

## 🔌 API REST

```http
POST /api/scan
Content-Type: application/json

{ "url": "http://example.com" }
```

```http
GET /api/scan/{scanId}
```

<details>
<summary><b>Exemple de réponse</b></summary>

```json
{
  "scanId": "abc123xyz",
  "target": "http://example.com",
  "status": "completed",
  "progress": 100,
  "results": {
    "ports": [{ "port": 80, "service": "HTTP", "state": "open" }],
    "technologies": [{ "name": "nginx", "category": "server", "version": "1.19.0" }],
    "vulnerabilities": [
      { "type": "sqli", "severity": "critical", "title": "SQL Injection in URL Parameter" }
    ]
  }
}
```
</details>

## 🚀 Installation

```bash
git clone https://github.com/Walidnsr/vulnscanner-app.git
cd vulnscanner-app
cp .env.example .env.local
npm install
npm run dev
```

Ouvrir **http://localhost:3000**.

<details>
<summary><b>☁️ Déploiement sur Azure (Terraform)</b></summary>

1. `npm run build`
2. Infrastructure Terraform : VM Ubuntu 22.04 LTS et Network Security Group (ports 22, 80, 3000)
3. `terraform init && terraform apply`
4. Serveur : Node.js, **nginx** en reverse proxy et **PM2** pour la gestion des processus
</details>

## ⚖️ Usage éthique

> [!WARNING]
> Cet outil est destiné à un usage **pédagogique** et aux **tests autorisés** uniquement.

- ✅ Scanner uniquement des sites dont vous êtes propriétaire, ou avec une autorisation écrite
- ✅ Utiliser des environnements de test (`testphp.vulnweb.com`)
- ❌ Ne jamais scanner un site sans autorisation

## 👥 Équipe

Eugene · Marlene · Collins · Jessica · **[Walid NASSIR ELHAK](https://github.com/Walidnsr)**

<p align="center">
  <a href="https://www.linkedin.com/in/walid-nassir-elhak-0a4870224/"><img src="https://img.shields.io/badge/LinkedIn-Walid_NASSIR_ELHAK-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
</p>
