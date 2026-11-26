# Hi, I'm Mateo <img src="https://api.iconify.design/lucide/hand.svg?color=%2358a6ff" width="30" align="absmiddle" />

**Telematics Engineering student** at Universidad de Montevideo (6th of 10 semesters) · Networks, AI, Data & Software Development

<img src="https://api.iconify.design/lucide/briefcase.svg?color=%2358a6ff" width="16" align="absmiddle" /> **Open to internships** in software development, AI, networking and IT
<img src="https://api.iconify.design/lucide/map-pin.svg?color=%2358a6ff" width="16" align="absmiddle" /> Uruguay · Italian citizen (EU work rights)
<img src="https://api.iconify.design/lucide/languages.svg?color=%2358a6ff" width="16" align="absmiddle" /> Spanish (native) · English (C2) · Portuguese (C2)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mateo_F._Nunez-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mateo-f-nunez)
[![Email](https://img.shields.io/badge/Email-mateonunez1820%40gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:mateonunez1820@gmail.com)

---

## <img src="https://api.iconify.design/lucide/zap.svg?color=%2358a6ff" width="22" align="absmiddle" /> At a Glance

- **Main language:** Python · also Java and JavaScript
- **Built:** a microservices streaming platform (team), a browser extension with CI and a cloud database, and data structures from scratch in Java
- **Comfortable with:** Docker, Git/GitHub Actions, SQL databases, REST APIs, networking fundamentals
- **Teamwork:** experience in multicultural teams (USA, Brazil, Argentina)
- **How I work:** I learn by building real projects and documenting them properly, using AI-assisted development (Claude Code) while reviewing design, security and commits myself

---

## <img src="https://api.iconify.design/lucide/folder-git-2.svg?color=%2358a6ff" width="22" align="absmiddle" /> Featured Projects

### <img src="https://api.iconify.design/lucide/music.svg?color=%2358a6ff" width="20" align="absmiddle" /> TeroMusic · Music Streaming Platform (Team of 4, 2026)
A music streaming web app built as **independent microservices**: users upload songs, a worker pool converts them to MP3 and generates waveforms, and listeners stream audio or join **live rooms** with synchronized playback.

- **Architecture:** 9 services behind an API gateway (JWT auth, rate limiting), communicating through **RabbitMQ events** (CloudEvents + JSON Schema contracts)
- **Infrastructure:** whole stack runs with one `docker compose up`, with healthchecks and persistent volumes
- **Security:** team security review (Nov 2026) that fixed 13 issues, including an FFmpeg SSRF via uploaded files, rate-limit bypass with spoofed `X-Forwarded-For`, and inflated play counts

*Tech:* Python · Node.js · React · WebSockets · PostgreSQL · Redis · MinIO (S3) · RabbitMQ · FFmpeg · Docker Compose

<img src="https://api.iconify.design/lucide/link.svg?color=%2358a6ff" width="14" align="absmiddle" /> [Repository](https://github.com/Teo1840/TeroMusic)

### <img src="https://api.iconify.design/lucide/network.svg?color=%2358a6ff" width="20" align="absmiddle" /> FamousRelatives · Browser Extension
Uses your FamilySearch family tree to find how you're related to a curated list of famous people (mostly Uruguayan and regional figures), and shows each relationship path as a card and a graph.

- Integrated an **external API** with rate limits, retries and caching
- Migrated a local Flask + SQLite app into a **serverless** browser extension
- Secured public data with **Row Level Security** and set up **CI** (ESLint, pytest, flake8, gitleaks)

*Tech:* JavaScript (Manifest V3) · IndexedDB · Supabase (Postgres + RLS) · vis-network · Python · GitHub Actions

<img src="https://api.iconify.design/lucide/link.svg?color=%2358a6ff" width="14" align="absmiddle" /> [Repository](https://github.com/Teo1840/famousrelatives)

### <img src="https://api.iconify.design/lucide/clapperboard.svg?color=%2358a6ff" width="20" align="absmiddle" /> UMovie · Movie Data Query System (Course Project, 2025)
Loads movie metadata, credits and **~1M user ratings** from CSV files and answers 6 queries (top-rated movies by language, highest-grossing collections, best-rated directors…).

- Implemented data structures **from scratch, without `java.util`**: linked list, hash tables (chaining, rehashing, linear/quadratic probing), BST, binary heap
- Chose the right structure for each query to keep performance reasonable on large datasets

*Tech:* Java · Gradle · OpenCSV · Gson

<img src="https://api.iconify.design/lucide/link.svg?color=%2358a6ff" width="14" align="absmiddle" /> [Repository](https://github.com/Teo1840/Obligatorio2025GM)

### <img src="https://api.iconify.design/lucide/dog.svg?color=%2358a6ff" width="20" align="absmiddle" /> Dogbnb · Pet Hosting Platform (Team Project)
Web platform for pet hosting following MVC architecture: user input handling, validations and business logic in a shared repository.

*Tech:* Java · SQL · JSP/Servlets

<img src="https://api.iconify.design/lucide/link.svg?color=%2358a6ff" width="14" align="absmiddle" /> [Repository](https://github.com/AlexFein123/Proyecto-TIC-Dogbnb)

---

## <img src="https://api.iconify.design/lucide/wrench.svg?color=%2358a6ff" width="22" align="absmiddle" /> Skills

**Languages & Frameworks**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?logo=mysql&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![Assembly](https://img.shields.io/badge/Assembly-555555)

**Tools & Infrastructure**

![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?logo=wireshark&logoColor=white)
![Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-1BA0D7?logo=cisco&logoColor=white)

| Area | What I've done |
|---|---|
| **Backend & APIs** | REST APIs with Flask and Java (JSP/Servlets), microservices with an API gateway and message queues |
| **Databases** | Relational design and SQL (MySQL, SQLite, PostgreSQL), Row Level Security in Supabase |
| **DevOps** | Docker / Docker Compose, CI with GitHub Actions (linting, tests, secret scanning) |
| **Networking** | Routing, switching and protocols; labs in Packet Tracer, traffic analysis with Wireshark |
| **IT Support** | Troubleshooting, Linux basics |

---

## <img src="https://api.iconify.design/lucide/book-open.svg?color=%2358a6ff" width="22" align="absmiddle" /> Education & Learning

**Telematics Engineering** (Computer Networks & Telecommunications) · Universidad de Montevideo · 6th of 10 semesters

- **This semester:** Distributed Systems · Digital Signal Processing · Electromagnetic Waves · Data Analysis
- **Completed:** Data Networks I & II · Operating Systems · Database Design I & II · Algorithm Analysis & Design · Software Engineering I · Digital Systems · Operations Research · Probability
- **On my own:** building with LLM APIs and AI-assisted development, testing and CI/CD, Git and documentation best practices
