<h1 align="center">Hi, I'm Viachaslau Biarko 👋</h1>

<h3 align="center">Backend Developer · Application Engineering · IT Infrastructure</h3>

<p align="center">Prague, Czechia · PHP · Symfony · Nette · SQL · REST APIs · Docker · Linux</p>

<p align="center">
  <a href="mailto:slava.biarko@gmail.com">Email</a> ·
  <a href="https://www.linkedin.com/in/slavassse/">LinkedIn</a> ·
  <a href="https://biarkvia.github.io/voltar-auto/">Web Development Demo</a>
</p>

---

## About Me

I'm a backend developer based in Prague with over a year of commercial software development experience and a Bachelor's degree in Informatics from FIT CTU.

At OXIT, I developed and maintained internal CRM applications using PHP, Nette, Doctrine ORM and MySQL/MariaDB. My work included multi-currency pricing, warehouse stock movement tracking, invoicing, order processing, SQL optimization, REST API integrations and software releases.

At Charles University, I worked with Windows and Linux servers, Active Directory, Microsoft 365, virtualization, network infrastructure and technical support. During the AI & Data Research Program at Axis FF, I explored Digital Twin architectures, data modeling and system interoperability.

My public projects focus on backend development, business information systems, API integrations, software architecture, automated testing and infrastructure automation. I also explore mobile development, systems programming and data structures.

---

## Core Technologies

### Backend

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge)
![Nette](https://img.shields.io/badge/Nette-3484D2?style=for-the-badge)
![Symfony](https://img.shields.io/badge/Symfony-000000?style=for-the-badge)
![Doctrine ORM](https://img.shields.io/badge/Doctrine_ORM-FC6A31?style=for-the-badge)
![Ruby on Rails](https://img.shields.io/badge/Ruby_on_Rails-D30001?style=for-the-badge)
![Ktor](https://img.shields.io/badge/Ktor-6558D3?style=for-the-badge)

### Databases

![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge)

### Frontend

![JavaScript](https://img.shields.io/badge/JavaScript-C7A600?style=for-the-badge)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge)
![React](https://img.shields.io/badge/React-087EA4?style=for-the-badge)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge)
![Astro](https://img.shields.io/badge/Astro-BC52EE?style=for-the-badge)

### Mobile & JVM

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=for-the-badge)
![Room](https://img.shields.io/badge/Room-386A20?style=for-the-badge)

### Infrastructure

![Linux](https://img.shields.io/badge/Linux-555555?style=for-the-badge)
![Windows Server](https://img.shields.io/badge/Windows_Server-0078D4?style=for-the-badge)
![Active Directory](https://img.shields.io/badge/Active_Directory-0078D4?style=for-the-badge)
![Hyper-V](https://img.shields.io/badge/Hyper--V-0078D4?style=for-the-badge)

### DevOps & Automation

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge)
![GitLab CI/CD](https://img.shields.io/badge/GitLab_CI%2FCD-FC6D26?style=for-the-badge)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge)

### Systems Programming

![C](https://img.shields.io/badge/C-555555?style=for-the-badge)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=for-the-badge)
![TCP/IP](https://img.shields.io/badge/TCP%2FIP-336791?style=for-the-badge)

- **Windows Server & Hyper-V** · Active Directory Domain Services, DNS, Group Policy drive mappings and PowerShell provisioning.
- **Ubuntu & Ansible** · Samba domain membership with Winbind, signed SMB and department shares with POSIX ACLs.
- **Backup & monitoring** · Scheduled backups with systemd timers, Zabbix alerts for overdue copies and recovery checks from Windows 11.


---

## Featured Projects

### FAVI Partner Order API

A Symfony REST API for accepting partner orders and updating delivery dates, with distinct handlers for each operation.

**Stack** · PHP, Symfony, Doctrine ORM, SQL, REST APIs, PHPUnit, Docker

[View repository](https://github.com/biarkvia/favi-api)

---

### Actifity · Sports bookings and event management

I built Actifity for sports organizers and their participants. Participants can filter classes by sport, date or location, book a place and cancel a reservation. Organizers create events and manage participant lists. I tested the booking flow with users in both roles.

**Stack** · PHP, Nette, Doctrine ORM, MySQL, JavaScript, REST APIs, Docker

[View repository](https://github.com/biarkvia/actifity)

---

### Windows-Linux Office Lab · Domain access and file server recovery

I built a four-VM office network on Hyper-V and tested it from an employee’s Windows 11 desktop. When I moved the account from Finance to Sales, Group Policy mapped the same `S:` drive to Sales. I verified that the employee could write there and that opening the old Finance share directly returned access denied.

In a recovery drill, I restored the Samba file server on a clean Ubuntu VM. **12 minutes 15 seconds** after I declared the outage, the employee could open the original path again. The restored file matched its SHA-256 checksum, and the department restrictions still held.

[View repository](https://github.com/biarkvia/windows-linux-office-lab) · [Recovery report](https://github.com/biarkvia/windows-linux-office-lab/blob/main/docs/step-8.md)

---

### Renewal Desk · Contract renewal tracking

Contract owners can track notice deadlines, receive reminders and record renewal decisions. Version checks protect concurrent edits, and overlapping background jobs produce a single reminder. Users can also paste a contract excerpt and review suggested dates alongside the wording that supports them.

**Stack** · Ruby on Rails, PostgreSQL, Solid Queue, OpenAI Responses API, Minitest, Docker

[View repository](https://github.com/biarkvia/renewal-desk)

---

### FirmaCheck

A TypeScript and Next.js app for looking up Czech companies by IČO in the ARES registry. It caches results in Turso, maps addresses and exports saved companies to CSV.

**Stack** · TypeScript, React, Next.js, Tailwind CSS, SQLite, Turso, REST APIs, Vercel

[View repository](https://github.com/biarkvia/firmacheck) · [Live demo](https://firmacheck-seven.vercel.app/)

---

### Station Directory · Offline Android app

Users can open a station and check each device's status and last contact, even after restarting the app offline. Room keeps the last successful response and distinguishes a station with zero devices from one whose devices have never been downloaded.

The test suite covers the API, database transactions and Compose screens, including a slow response arriving after the user has switched stations. GitHub Actions runs the checks and publishes a signed APK for release tags.

**Stack** · Kotlin, Jetpack Compose, Room, Ktor, Coroutines, Flow, Navigation 3, Firebase Crashlytics

[View repository](https://github.com/biarkvia/station-directory) · [Download the Android release](https://github.com/biarkvia/station-directory/releases/latest)

---

## More Projects

### Symfony Shop

A PHP storefront with a cart, checkout and EasyAdmin back office. Tests cover order rules and checkout against a simulated payment gateway.

[View repository](https://github.com/biarkvia/symfony-shop)

---

### VOLTAR AUTO · Ukázka webu

Ukázka webu pro fiktivní pražský autoservis VOLTAR AUTO. Prohlédněte si služby a galerii dílny nebo si vyzkoušejte poptávkový formulář bez odesílání údajů.

[Otevřít živou ukázku](https://biarkvia.github.io/voltar-auto/) · [Zdrojový kód](https://github.com/biarkvia/voltar-auto)

---

### R-Tree · Spatial indexing in Kotlin

I built a file-backed index for multidimensional rectangles. It can find all rectangles intersecting a region or the nearest neighbors to a point. The Compose Desktop app lets you insert data and try both queries. The experiments compare the index with a linear scan as the number of dimensions changes.

**Stack** · Kotlin/JVM, Compose Desktop, binary file I/O, Gradle

[View repository](https://github.com/biarkvia/vwm_r_tree) · [Experiment results](https://github.com/biarkvia/vwm_r_tree/tree/main/experiment_results)

---

### CDN IPv6 routing & NGINX

A C++ router selects a point of presence by matching an EDNS Client Subnet against the most specific IPv6 prefix. A separate NGINX header filter written in C exposes the cache key in a response header for inspection.

**Stack** · C++, C, IPv6, NGINX, LuaJIT FFI, CMake

[View repository](https://github.com/biarkvia/cdn77-infrastructure-tasks)

---

### HR & Timesheet Platform

An early-stage Ktor backend with PostgreSQL migrations for employees, timesheets and approval history. Its readiness endpoint checks the database connection.

[View repository](https://github.com/biarkvia/hr-and-timesheet-platform)

---

### C++ networking & systems exercises

A TCP server that forks a process per client, alongside separate threading and synchronization exercises, algorithms, and experiments with MongoDB and the Elastic Stack.

[View repository](https://github.com/biarkvia/biarkvia_repository)

---

## Education

**BSc in Informatics · Web Engineering**

Faculty of Information Technology, Czech Technical University in Prague · 2021 - 2026

---

<p align="center">Explore my pinned repositories below ↓</p>
