<a href="https://www.linkedin.com/in/rachid-jeffali-python-dev/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img src="assets/banner-light.svg" alt="Rachid Jeffali, Backend Architect : architecture logicielle, SaaS, DDD, performance et concurrence, open source sur PyPI, IA Engineering.">
  </picture>
</a>

<p align="center">
  <a href="https://www.linkedin.com/in/rachid-jeffali-python-dev/"><img src="https://img.shields.io/badge/LinkedIn-Rachid%20Jeffali-0A66C2?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2MtMS4xNDQgMC0yLjA2My0uOTI2LTIuMDYzLTIuMDY1IDAtMS4xMzguOTItMi4wNjMgMi4wNjMtMi4wNjMgMS4xNCAwIDIuMDY0LjkyNSAyLjA2NCAyLjA2MyAwIDEuMTM5LS45MjUgMi4wNjUtMi4wNjQgMi4wNjV6bTEuNzgyIDEzLjAxOUgzLjU1NVY5aDMuNTY0djExLjQ1MnpNMjIuMjI1IDBIMS43NzFDLjc5MiAwIDAgLjc3NCAwIDEuNzI5djIwLjU0MkMwIDIzLjIyNy43OTIgMjQgMS43NzEgMjRoMjAuNDUxQzIzLjIgMjQgMjQgMjMuMjI3IDI0IDIyLjI3MVYxLjcyOUMyNCAuNzc0IDIzLjIgMCAyMi4yMjIgMGguMDAzeiIvPjwvc3ZnPg==" alt="Rachid Jeffali sur LinkedIn"></a>
  <a href="https://www.credly.com/users/rachid-jeffali"><img src="https://img.shields.io/badge/Credly-Certifications-FF6B00?style=for-the-badge&logo=credly&logoColor=white" alt="Badges de certification de Rachid Jeffali sur Credly"></a>
  <a href="#-open-source"><img src="https://img.shields.io/badge/PyPI-3%20biblioth%C3%A8ques-3775A9?style=for-the-badge&logo=pypi&logoColor=white" alt="Bibliothèques de Rachid Jeffali publiées sur PyPI"></a>
  <a href="https://donnees-france.fr"><img src="https://img.shields.io/badge/donnees--france.fr-en%20production-0B6E4F?style=for-the-badge&logo=googlemaps&logoColor=white" alt="donnees-france.fr, plateforme de données publiques par commune"></a>
  <a href="https://github.com/jrachid"><img src="https://img.shields.io/github/followers/jrachid?style=for-the-badge&logo=github" alt="Abonnés GitHub de Rachid Jeffali"></a>
</p>

## 🚀 Ce que je fais en ce moment

- 💼 **Backend Architect & Full-Stack Engineer chez XPONE** : plateforme SaaS B2B d'automatisation de la prospection multicanale, en Kotlin / Spring Boot sur PostgreSQL
- 🗺️ **Créateur de [donnees-france.fr](https://donnees-france.fr)** : les données publiques françaises (INSEE, DVF, OFGL, RNE…) transformées en indicateurs comparables pour 35 000+ communes
- 📦 **Auteur de bibliothèques Python open source** publiées sur PyPI : [seedgraph](https://github.com/jrachid/seedgraph), [tabcustody](https://github.com/jrachid/tabcustody), [plancliff](https://github.com/jrachid/plancliff)
- 🤖 **Développement augmenté par LLM, encadré par des garde-fous exécutables** : harnais d'agents versionné dans le dépôt, test rouge d'abord, revue adverse multi-modèles avant fusion
- 🧑‍💻 **Disponible en freelance** pour de l'architecture backend, de la performance ou de la mise en production de SaaS

## 🏆 Certifications

- 🐍 **Tosa Python 3 : 913/1000, niveau Expert** (Isograd, novembre 2024)
- 🐍 **Langage Python** (Éditions ENI, RS6701 France Compétences, février 2026)
- 🐍 **PCAP, Certified Associate in Python Programming** (Python Institute, août 2023)
- 🐍 **PCEP, Certified Entry-Level Python Programmer** (Python Institute, juin 2023)
- ☁️ **AWS Certified Developer, Associate** (DVA-C02, en préparation)

Tous les badges sont vérifiables sur [Credly](https://www.credly.com/users/rachid-jeffali).

## 📈 Réalisations

| Projet | Ce que j'ai fait | Impact |
| --- | --- | --- |
| **XPONE**, SaaS B2B | Refonte du modèle de concurrence de l'enrichissement : transaction coupée en trois, Java Virtual Threads | Connexion PostgreSQL tenue 3–5 s → ~10 ms · de 5 à **1 000+ opérations simultanées** |
| **XPONE**, SaaS B2B | Monolithe modulaire en DDD, frontières vérifiées par ArchUnit, ~6 000 tests backend et 1 000+ tests front | **182 déploiements en 90 jours** (~14 par semaine) · 58 min du commit à la production |
| **XPONE**, SaaS B2B | Résolution d'un OOM en production : `statement_timeout`, pagination, test qui interdit les listes non bornées | Requête de 5,7 min supprimée, retour bloqué par un test |
| [**donnees-france.fr**](https://donnees-france.fr) | Pipelines Python, API FastAPI sur PostgreSQL/PostGIS, application Next.js, cache Node.js écrit sur mesure | **35 000+ fiches communes** · migration de domaine sans perte de référencement |
| **ASSUR POWER**, freelance | 5 plateformes d'acquisition de leads : Next.js 16, Cloud Functions v2, Firestore fermé au navigateur | Zéro perte de lead : la demande est persistée avant la notification |
| **Wassati** | Backend d'une plateforme SaaS d'analyse de contenus, traitements découplés par Apache Kafka | Pipelines multilingues (FR, EN, ES) en production pendant 6 ans |
| **Formation** | Backend, architecture logicielle, qualité du code et tests automatisés pour des équipes de développeurs | Grands comptes dont **Orange** et **CANAL+** |

## 📦 Open source

| Projet | Ce qu'il fait | Version |
| --- | --- | --- |
| [seedgraph](https://github.com/jrachid/seedgraph) | Remplit une base de test avec un graphe d'objets SQLAlchemy cohérent en un seul appel, puis vérifie chaque clé étrangère | [![PyPI](https://img.shields.io/pypi/v/seedgraph?color=3775A9&label=PyPI)](https://pypi.org/project/seedgraph/) |
| [tabcustody](https://github.com/jrachid/tabcustody) | Prouve, sans exécuter le fichier, qu'un modèle tabulaire en contexte (TabPFN, TabICL, TabDPT) contient ses données d'entraînement | [![PyPI](https://img.shields.io/pypi/v/tabcustody?color=3775A9&label=PyPI)](https://pypi.org/project/tabcustody/) |
| [plancliff](https://github.com/jrachid/plancliff) | Trouve les requêtes PostgreSQL qui deviennent des centaines de fois plus lentes quand Postgres passe au plan générique, et fait échouer la CI avant la production | [![PyPI](https://img.shields.io/pypi/v/plancliff?color=3775A9&label=PyPI)](https://pypi.org/project/plancliff/) |
| [cgu-checklist](https://github.com/jrachid/cgu-checklist) | Extension navigateur et CLI qui tirent des conditions générales une check-list, chaque point justifié par la clause exacte | |
| [grap](https://github.com/jrachid/grap) | Gestionnaire de téléchargements en Go sans dépendance : morceaux en parallèle, reprise exacte après coupure, flux HLS | |
| [claude-skills](https://github.com/jrachid/claude-skills) | Plugin Claude Code : documentation de base de code dont chaque affirmation est vérifiée dans le code | |

## 🛠️ Stack technique

<p>
  <img src="https://skillicons.dev/icons?i=python,fastapi,django,kotlin,spring,ts,nodejs,nextjs,react,go,postgres,kafka,docker,gitlab,githubactions,aws,gcp,firebase,cloudflare,linux" alt="Python, FastAPI, Django, Kotlin, Spring, TypeScript, Node.js, Next.js, React, Go, PostgreSQL, Kafka, Docker, GitLab, GitHub Actions, AWS, Google Cloud, Firebase, Cloudflare, Linux" />
</p>

- **Architecture :** DDD, architecture hexagonale, Clean Architecture, monolithe modulaire, conception d'API
- **Backend :** Python, TypeScript / Node.js, Kotlin / JVM, Go, FastAPI, Django, Spring Boot
- **Données :** PostgreSQL, PostGIS, SQLAlchemy, Hibernate / JPA, Apache Kafka, pandas
- **Performance & fiabilité :** concurrence, Java Virtual Threads, verrous optimistes et distribués, observabilité, disjoncteurs
- **Tests & qualité :** TDD, BDD, tests d'architecture, tests de mutation, Pytest, JUnit, Playwright, Testcontainers, ArchUnit
- **Frontend :** Next.js, React, HTMX, Tailwind CSS, ECharts, MapLibre
- **DevOps & cloud :** Docker, GitLab CI/CD, GitHub Actions, Cloudflare, AWS, Firebase, n8n
- **IA :** Claude Code, Codex, Gemini, MCP, agents, skills, hooks, scikit-learn, spaCy

---

<p align="center">🇫🇷 France · Remote · 💬 Le plus simple pour me joindre : <a href="https://www.linkedin.com/in/rachid-jeffali-python-dev/">LinkedIn</a></p>
