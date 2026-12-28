
![GitHub Stars](https://img.shields.io/github/stars/egandavidpatrick-del/saubon-synogen?style=social)
![GitHub Issues](https://img.shields.io/github/issues/egandavidpatrick-del/saubon-synogen)
![License](https://img.shields.io/github/license/egandavidpatrick-del/saubon-synogen)
![Last Commit](https://img.shields.io/github/last-commit/egandavidpatrick-del/saubon-synogen)

## Project Navigator & Enola User Guides
* [01. Architectural Diagram - Primary Unlocker Model](images/enola-server/image7.png)
* [02. Enola Backend MariaDB Database Monitor User Guide](guides/user-guides/PROJECT%20NAVIGATOR%20ENOLA%20USER%20GUIDE%20VERSION%201.0.pdf)
* [03. Project Navigator: Account Recovery User Guide](guides/user-guides/PROJECT%20NAVIGATOR%20ACCOUNT%20RECOVERY%20USER%20GUIDE%20VERSION%204.0.pdf)
* [04. Project Navigator: Administrators User Guide](guides/user-guides/PROJECT%20NAVIGATOR%20ADMINISTRATORS%20USER%20GUIDE%20VERSION%204.0.pdf)
* [05. Project Navigator: Enola Record Unlock Viewer User Guide](guides/user-guides/PROJECT%20NAVIGATOR%20ENOLA%20RECORD%20UNLOCK%20VIEWER%20USER%20GUIDE%20VERSION%201.0.pdf)
* [06. Project Navigator: Login User Guide](guides/user-guides/PROJECT%20NAVIGATOR%20LOGIN%20USER%20GUIDE%20VERSION%204.0.pdf)
* [07. Project Navigator: Messages User Guide](guides/user-guides/PROJECT%20NAVIGATOR%20MESSAGES%20USER%20GUIDE%20VERSION%204.0.pdf)
* [08. Project Navigator: MyProfile User Guide](guides/user-guides/PROJECT%20NAVIGATOR%20MYPROFILE%20USER%20GUIDE%20VERSION%204.0.pdf)
* [09. Project Navigator: New User Registration User Guide](guides/user-guides/PROJECT%20NAVIGATOR%20NEW%20USER%20REGISTRATION%20GUIDE%20VERSION%204.0.pdf)
* [10. Project Navigator: Operational User Guide](guides/user-guides/PROJECT%20NAVIGATOR%20OPERATIONAL%20USER%20GUIDE%20VERSION%204.0.pdf)
* [11. Project Navigator: Record Locking User Guide](guides/user-guides/PROJECT%20NAVIGATOR%20RECORD%20LOCKING%20USER%20GUIDE%20VERSION%204.0.pdf)
* [12. Project Navigator: Installation & Deployment Considerations User Guide](guides/install-guides-considerations/MULTI%20USER%20PROJECT%20NAVIGATOR%20INSTALLATION%20&%20DEPLOYMENT.pdf)
* [13. Project Navigator: Remote Working Considerations User Guide](guides/install-guides-considerations/REMOTE%20WORKING%20&%20MULTI%20USER%20PROJECT%20NAVIGATOR.pdf)
* [14. Project Navigator: Does your Directory Structure Align with Project Navigator Considerations User Guide](guides/install-guides-considerations/DOES%20YOUR%20COMPANY'S%20PROJECT%20DIRECTORY%20STRUCTURE%20ALIGN%20WITH%20THE%20PROJECT%20NAVIGATOR%20WEB%20APPLICATION%20WORKFLOW.pdf)

#  Multi-User Project Navigator

## Go to the table of contents below and click the Live Demo Link for demo videos.
## Go to the table of contents below and click the Enola Architecture Link for self-healing stale locks demo video.

<b>On-premises multi-user project directory management for AEC organisations</b>

Project Navigator provides a centralised, searchable catalogue of thousands of engineering and construction project directories.

Built with <b>PHP, MariaDB, JavaScript and C#,</b> the platform provides authentication, role-based access, project management and concurrent multi-user access.

Its companion <b>Enola</b> service provides autonomous stale-record recovery and primary/backup failover so abandoned browser sessions don't leave records permanently locked. 

### Repository Scope

> The production application was developed as a bespoke production development, its source code remains private. This repository intentionally contains the public technical documentation, architecture, screenshots, video demonstrations and deployment guidance rather than the proprietary application source.

## At a Glance

✔ Full-stack enterprise web application
✔ Secure authentication and authorisation
✔ Modern user interface
✔ Role-based access control
✔ Comprehensive documentation

# The problem

AEC organisations can accumulate thousands of project directories across shared network storage.

Finding a historical project can mean navigating:
```text
P:\2026 Projects
 └── [26L001 PROJECT NAME]
     └── WIP / Shared / Published / Archive / Resources / Incoming
```
```text
P:\2022 Projects
 └── [22L200 PROJECT NAME]
     └── WIP / Shared / Published / Archive / Resources / Incoming
```

# 🧭 Multi-User Project Navigator
<h3>Find Project Directories in Seconds</h3> 

---


<i>Project Navigator directory management platform enabling AEC teams to traverse thousands of historical and active project directories in seconds.</i>
<p align="left">
<img src="./images/project-navigator/image1.png" width=100%">
</p>
💡 **Tip:** Click the hero image to view the full-size version.

---

## The interesting part: Enola

Navigator uses pessimistic record locking to prevent conflicting edits or deletes. Because browser sessions can terminate unexpectedly, locks can become orphaned.

<b>Enola is a C# visible Windows Client paired with a hidden Windows Service designed to recover those locks automatically.</b>

- Continuously monitors locked records
- Detects stale locks
- Automatically releases locks after the configured timeout
- Maintains audit/logging information
- Uses a primary/backup unlocker model
- Continues operating when the visible client is stopped

<h3>Enola :- Architectural Diagram - Primary Unlocker Model</h3>

<img src="./images/enola-server/image7.png" width="100%">

---

## Where did Enola come from?

The name Enola carries a personal origin from Arizona in the American Southwest. In Navajo tradition, Enola a name given to a baby girl associated with the magnolia, a symbol of quiet strength, resilience, and enduring grace.
That meaning sits at the heart of this architecture: software designed not for noise or complexity, but for calm, resilient, and steady execution under load.

---

<a id="enterprise-project"></a>

## 📑 Table of Contents


| 📖 Overview | 📚 Resources | 🛠️ Technical | 📈 About |
|:-----------:|:------------:|:------------:|:----------:|
| 🌐 [Platform Overview](#platform-overview) | 🔴 [Live Demo](#live-demo) | ✨ [Key Features](#key-features) | 📊 [Results](#results) |
| 📁 [Directory Structure](#typical-engineering-project-directory-structure) | 🖼️ [Screenshots](#screenshots-project-navigator--enola) | 🏗️ [Enola Architecture](#enola-architecture) | 🚦 [Project Status](#project-status) |
| 💡 [Solution](#solution) | 📦 [Contents](#repository-contents) | 🛠️ [Tech Stack](#tech-stack) | 👤 [Author](#author) |
| 👥 [Who Is It For](#who-is-it-for) | 📚 [Documentation](#documentation) | ⚙️ [System Prerequisites & Hardware](#operational-infrastructure) | |
| 🚀 [Why It's Better](#why-is-it-better-than-traditional-workflows) | | | |


---

## 🏗 Software Design Philosophy

> **No AI. No ML. No Internet. No fluff. Just engineering.**

Project Navigator & Enola are built like the structures I trust — with reinforced concrete and steel. What that means for your company's workflow:

* **Predictable:** It does exactly what you expect, every single time you run it.
* **Dependable:** Zero "calls home." No hidden telemetry, and no random updates breaking your pipeline.
* **Built to Last:** Engineered for real AEC production environments, not flash demos or software trends.

I build software the way it was 20 years ago: solve the actual problem, then get out of your way. Like a good bridge, it should work flawlessly on day 1 and day 1,001. Same result. No surprises. That’s the standard I hold myself to. That’s Project Navigator & Enola.

---

[Back to top](#enterprise-project)
<a id="platform-overview"></a>
## 🌐 Platform Overview
The Project Navigator Platform was originally developed for the AEC (Architecture, Engineering & Construction) industry, where organisations commonly manage projects using structured directory systems similar to the examples below.

[Back to top](#enterprise-project)
<a id="typical-engineering-project-directory-structure"></a>

## 📁 BIM ISO 19650 Directory Structure as supported by Project Navigator

The project shown below is fictitious. No client data is displayed.

```text
P:\2017 Projects
  ├── [17L441 Lakeview Housing Estate Water Mains]
  |   ├─── 00_README.txt
  |   ├─── 01_WIP
  |   ├─── 02_SHARED
  |   ├─── 03_PUBLISHED
  |   ├─── 04_ARCHIVE
  |   ├─── 05_RESOURCES
  |   └──  06_INCOMING
  ├── [17L094 PROJECT NAME]
  |   ├─── 00_README.txt
  |   ├─── 01_WIP
  |   ├─── 02_SHARED
  |   ├─── 03_PUBLISHED
  |   ├─── 04_ARCHIVE
  |   ├─── 05_RESOURCES
  |   └──  06_INCOMING
  ├── 17L003 The Third Project
  ├── 17L010 The Tenth Project
  └── 17L100 The Hundredth Project

P:\2019 Projects
  ├──  [19L233 PROJECT NAME]
  |   ├─── 00_README.txt
  |   ├─── 01_WIP
  |   ├─── 02_SHARED
  |   ├─── 03_PUBLISHED
  |   ├─── 04_ARCHIVE
  |   ├─── 05_RESOURCES
  |   └──  06_INCOMING
  ├── [19L156 PROJECT NAME]
  |   ├─── 00_README.txt
  |   ├─── 01_WIP
  |   ├─── 02_SHARED
  |   ├─── 03_PUBLISHED
  |   ├─── 04_ARCHIVE
  |   ├─── 05_RESOURCES
  |   └──  06_INCOMING
  ├── 19L003 The Third Project
  ├── 19L010 The Tenth Project
  └── 19L100 The Hundredth Project

```
Navigator is designed around structured AEC project directories inspired by BIM ISO 19650 workflows. See the [ /guides/user-guides/iso-19650-directory-model.md] in this repository for the full structure.

---
[Back to top](#enterprise-project)
<a id="repository-contents"></a>
## 📦 Repository Contents

```text
/guides/install-guides-considerations
  Does Your Company's Projects Directory Structure Align with the Navigator Web Application Workflow (PDF)
  Installation & Deployment (PDF)
  Remote Working (PDF)
  
/guides/user-guides
  Project Navigator User guides (PDF)
  Enola client server User guide (PDF)
  iso-19650-directory-model

/images/project-navigator
  Project Navigator screenshots

/images/enola-server
  Enola client server screenshots

/logs
  Visible logs generated by Enola Client
  Hidden logs generated by Enola Service
```

---
[Back to top](#enterprise-project)
<a id="documentation"></a>
## 📚 Documentation

This repository includes:

* User Guides
* Installation Documentation
* Operational Considerations
* Application Screenshots
* Execution Logs
* BIM ISO 19650 Directory Structure

---
[Back to top](#enterprise-project)
<a id="key-features"></a>
## ✨Key Features

- Project Search — Quickly find projects by structured metadata.
- Project Management — Create, edit, and manage project records.
- Directory Navigation — Open project locations directly from Navigator.
- Multi-User Access — Multiple users can work concurrently.
- Record Locking — Prevents conflicting edits or deletes.
- Automatic Lock Recovery — Enola releases abandoned/stale locks.
- Primary/Backup Failover — Enola maintains lock-recovery availability.
- Authentication & Authorisation — Account and role-based access control.
- Administration Portal — Manage users, permissions and system data.
- Account Recovery — Email-assisted password, username and email recovery.
- Audit/Operational Logging — Records important system/service activity.
- On-Premises Deployment — Runs within the organisation's existing infrastructure.

---
[Back to top](#enterprise-project)
<a id="tech-stack"></a>
## 🛠 Tech Stack

| Component                             | Technology                                  | Responsibility                                                                              |
| ------------------------------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Web UI                                | AJAX / HTML / CSS / Bootstrap / JS / jQuery | Client-side presentation and asynchronous data fetching                                     |
| Web application                       | PHP                                         | Server-side business logic, API endpoints, and session management                           |
| Database                              | MariaDB                                     | Relational data storage, data persistence, and transactional integrity                      |
| Background service                    | C#                                          | Continuous daemon execution, system health monitoring, and automated concurrency management |
| Operator client                       | C# WinForms                                 | Enola Client application                                                                    |
| Email                                 | PHPMailer                                   | Account recovery                                                                            |
| Web server                            | Apache                                      | Application hosting                                                                         |
| Runtime                               | XAMPP                                       | On-prem deployment                                                                          |
| Enola Record Unlock Viewer            | Vue                                         | Beautified Hidden & Visible record unlock log file viewer                                   |

<h4>Integrated Development Environment</h4>

- Microsoft Visual Studio 2022
  
<h4>Packager-Deployment</h4>

- Microsoft Visual Studio 2022 Installer Projects
--- 
## Does your workflow fit the Project Navigator way of working?

If your company’s directory structure aligns with the sample BIM ISO 19650 directory structures defined above, the Project Navigator web application can be adapted and used to manage and coordinate the project directory workflow throughout your organisation.

--- 

## Project Navigator and Enola Deployment Architecture

The Navigator system consists of approximately 62 PHP scripts that collectively define the Navigator web application. This application represents the user-facing side of the system and is the primary interface through which users interact with the platform.

Enola, by contrast, functions as the backend service layer of the overall system architecture.

The intended deployment model for both Navigator and Enola is an on-premises company file server environment. All application data is stored locally within the company infrastructure rather than in external cloud services.

The deployment stack is based on XAMPP, which provides the core runtime environment, including:

* Apache as the web server
* PHP as the application runtime
* MariaDB as the database server

Typically, the Navigator web application is deployed under Apache within the XAMPP environment.

MariaDB hosts the application databases and tables, including:

* The `projects` database and corresponding `projects` table
* The `accounts` database and corresponding `user_accounts` table

Enola is designed to operate as a continuously running backend service. Its primary responsibility is to connect to the MariaDB server and monitor both the `projects` and `user_accounts` tables for locked records.

Enola polls these tables approximately once per second. If locked records are detected, Enola evaluates the age of the lock. Any record that has remained locked for five minutes or longer is automatically unlocked by Enola.

This automatic unlocking process applies to both:

* project records within the `projects` table
* user account records within the `user_accounts` table

The purpose of this mechanism is to prevent stale or abandoned record locks from persisting indefinitely, thereby maintaining record accessibility and operational continuity for users of the Project Navigator application.

Once deployed, the Project Navigator system operates autonomously.

--- 
[Back to top](#enterprise-project)
<a id="enola-architecture"></a>
## 🏗️ Enola Architecture 
<h3>Enola Asynchronous Servers: Two Hearts, Two Heart Beats, One Pulse - Fire and Forget</h3>

The system uses a dual-mode Enola client and service backend, packaged as a single x64 executable. It includes a dedicated Windows installer `(.MSI)` and bootstrapper `(setup.exe)` for automated setup and configuration across all file servers. Enola can also be cleanly uninstalled via Programs and Features in the Control Panel.

<h3>Enola Visible Client App</h3>
Asynchronous user-facing server instance responsible for:

- Monitoring: Real-time status and user activity
- Full record unlocking traceability: Tracks who unlocks projects and user_accounts records
- Operational logging: User-level events and errors
- Automated health monitoring: Client-side diagnostics
  
<h3>Enola Hidden Service App</h3>
Asynchronous background server responsible for:

- Background monitoring: Continuous system checks when client is closed or stopping the client server
- Takeover record unlocking: Becomes Primary Unlocker status on client exit or stopping the client server
- Full record unlocking traceability: Tracks who unlocks projects and user_accounts records
- Operational logging: Service-level events and errors
- Automated health monitoring: Backend diagnostics
  
Primary Unlocker mechanism: Only one instance holds unlock rights for projects and user_accounts tables at a time. The Enola Visible Client App holds Primary Unlocker during active use. On client shutdown or stopping the client server, the Enola Hidden Service App automatically takes over. Enola as ever never misses a beat. When the file server boots up the Enola Hidden Service App by default it is the Primary Unlocker.

### Setup & Removal

* **Install:** Run `setup.exe` with administrator rights, keep the default `C:\Program Files\Enola\` folder, and enable access for all users.
* **Remove:** Uninstall the tool through Windows Control Panel under Programs and Features.

---
## Enola: Self-Healing Stale Locks Automatic Recovery — No IT Intervention Required
```text
FAILURE RECOVERY TEST

Browser A ──┐
            ├── edit record
Browser B ──┘
      │
      ▼
Both sessions forcibly terminated
      │
      ▼
Record remains locked
      │
      ▼
Enola detects stale lock
      │
      ▼
5-minute threshold reached
      │
      ▼
Lock automatically released
      │
      ▼
Record available again
```

**Demo:** [Enola Self-Healing Stale Locks Automatic Recovery Demo](https://youtu.be/1D1VnXFSG4o)

- The stale locks are gone. The Enola backend service removed them automatically with no IT intervention.
- As shown in the video, the log file is automatically generated by the Enola Service and appears in the Logs directory within File Explorer. The log file’s properties show the creation date and time and last modified date and time, confirming that the unlock operations were executed in real time.
- View the image at the end of this section to see the log file as created in the video as seen in the Enola Record Unlock Viewer.

For a full breakdown of Enola and associated visible/hidden log files and PID naming check the [Enola Backend MariaDB Database Monitor User Guide] in the Project Navigator & Enola User Guides section at the top of this repository.

**Observation:** Hidden unlocks at exactly 5:00, Visible at 5:02 due to notification console display.

<h3>Enola Record Unlock Viewer</h3>

**The log file as created in the video as seen in the Enola Record Unlock Viewer**

<p align="left">
<img src="./images/enola-server/image8.png" width="99%">
</p>
💡 **Tip:** Click the image for the full-size version.


---
[Back to top](#enterprise-project)
<a id="screenshots-project-navigator--enola"></a>
## 🖼️ Screenshots Project Navigator & Enola



<h3>New User Registration & Login</h3>

<p align="left">
  <img src="./images/project-navigator/image7.gif" alt="New User Registration" width="49%">
  <img src="./images/project-navigator/image10.gif" alt="Login" width="49%">
</p>

<h3>Account Recovery Email Retrieval & Username Retrieval</h3>

<p align="left">
  <img src="./images/project-navigator/image11.gif" alt="Account Recovery Email Retrieval" width="49%">
  <img src="./images/project-navigator/image12.gif" alt="Username Retrieval" width="49%">
</p>

<h3>Account Recovery Reset Password & Change Password</h3>

<p align="left">
  <img src="./images/project-navigator/image13.gif" alt="Account Recovery Reset Password" width="49%">
  <img src="./images/project-navigator/image14.gif" alt="Change Password" width="49%">
</p>


<h3>Search all Projects & Search Projects to Modify</h3>

<p align="left">
  <img src="./images/project-navigator/image2.gif" alt="Search all Projects" width="49%">
  <img src="./images/project-navigator/image3.gif" alt="Search Projects to Modify" width="49%">
</p>

<h3>Edit MyProfile or Create a New Entry</h3>

<p align="left">
<img src="./images/project-navigator/image4.gif" alt="Edit MyProfile" width="49%">
<img src="./images/project-navigator/image5.gif" alt="Create a New Entry" width="49%">
</p>

<h3>Search Users to Modify Access Privileges & Grant/Revoke User Privileges</h3>
<p align="left">
<img src="./images/project-navigator/image6.gif" alt="Search Users to Modify Access Privileges" width="49%">
<img src="./images/project-navigator/image15.gif" alt="Grant/Revoke User Privileges" width="49%">
</p>

<h3>Project in use Notification & User account in use Notification</h3>

<p align="left">
  <img src="./images/project-navigator/image8.gif" alt="Project in use Notification" width="49%">
  <img src="./images/project-navigator/image9.gif" alt="User account in use Notification" width="49%">
</p>
💡 **Tip:** Click the image for the full-size version.

---

<h3>Enola :- Server is running & Enola :- Server is stopped</h3>

<p align="left">
  <img src="./images/enola-server/image1.png" alt="Enola :- Server is running & Enola" width="49%">
  <img src="./images/enola-server/image2.png" alt="Enola :- Server is stopped" width="49%">
</p>


<h3>Enola :- About & Enola :- Server is running</h3>

<p align="left">
  <img src="./images/enola-server/image3.png" alt="Enola :- About & Enola" width="49%">
  <img src="./images/enola-server/image4.png" alt="Enola :- Server is running" width="49%">
</p>

<h3>Enola :- Server is stopped & Enola :- Only one enola client instance allowed to run</h3>

<p align="left">
  <img src="./images/enola-server/image5.png" alt="Enola :- Server is stopped" width="49%">
  <img src="./images/enola-server/image6.png" alt="Enola :- Only one enola client instance allowed to run" width="49%">
</p>
💡 **Tip:** Click the image for the full-size version.

---


<a id="solution"></a>
[Back to top](#enterprise-project)
## 💡 Solution

The Project Navigator solves directory chaos by deploying an on-premises web and desktop hybrid platform that indexes legacy directories into a centralised database.

It pairs a <b>PHP/Apache web interface</b> for instant user query retrieval with an autonomous <b>C# background worker (Enola)</b> to ensure real-time concurrency and lock recovery.

This centralised environment allows project records to be located in seconds eliminating manual directory navigation, reducing search time, and improving access to construction knowledge.

The platform provides a shared catalogue of project information across the organisation, enabling AEC teams to:

- <b>Quickly retrieve</b> historical and current project records.
- <b>Access project information</b> through a structured search environment.
- <b>Improve visibility</b> of engineering projects across departments.
- <b>Increase accessibility</b> to organisational knowledge and technical records.
- <b>Reduce time spent</b> locating engineering documentation and project assets.
- <b>Bookmark</b> and quickly access frequently used projects.

  By consolidating project directory information into a unified catalogue system, the solution improves efficiency, strengthens knowledge retention, and supports faster access to the information required for construction decision-making.


---
[Back to top](#enterprise-project)
<a id="who-is-it-for"></a>
## 👥 Who Is It For?

Designed for AEC organisations managing multi-user engineering workflows involving:

* Project Managers
* Architects
* Engineers
* BIM Information Managers
* BIM Coordinators
* BIM Technicians
* CAD Technicians
* Consultants
* Contractors
* Document Controllers

---
[Back to top](#enterprise-project)
<a id="why-is-it-better-than-traditional-workflows"></a>
## 🚀 Why Is It Better Than Traditional Workflows?

Traditional AEC workflows rely on engineers manually clicking through nested, labyrinthine directory structures on local network drives (e.g., P:\2026 Projects\...) to find historical drawings or project data. This process is slow, isolated, prone to human error, and creates systemic collaboration bottlenecks.

<b>Project Navigator replaces this manual browsing model with an instant, database-backed directory catalog.</b> Instead of relying on disconnected paths, emails, and local spreadsheets, all stakeholders operate from a unified platform that retains structural consistency without altering the physical files on disk.

Compared to traditional manual workflows, this system provides distinct advantages:

- <b>Instant Discovery vs. Manual Deep-Browsing:</b> Users query a central, catalogue via a web UI to locate project records across thousands of directories in seconds, completely eliminating manual path traversal.
- <b>Automated Concurrency Handling vs. Disconnected Work:</b> Traditional file browsing lacks record-level governance. The platform implements pessimistic record locking to prevent conflicting multi-user edits or deletes, keeping data safe during high-concurrency operations.
- <b>Self-Healing Infrastructure vs. IT Support Dependence:</b> If a traditional network file is left locked by an abandoned user session, it requires manual IT intervention. Navigator’s autonomous background service (Enola) evaluates and automatically flushes out stale locks after 5 minutes, ensuring 24/7/365 uptime without administrative overhead.
- <b>Local Data Sovereignty vs. Cloud Security Risks:</b> Many construction firms handle sensitive infrastructure data restricted by legal local compliance. This solution delivers modern, web-based search functionality completely on-premises within the company’s internal network, preventing external cloud exposure.

---
[Back to top](#enterprise-project)
<a id="operational-infrastructure"></a>
## ⚙️ System Prerequisites & Hardware

**Development and Test Environment**

- Developed and tested on Windows 11 Pro x64-bit using XAMPP, Apache, PHP, MariaDB and Visual Studio 2022.

**Software Requirements**
- XAMPP
- Apache 
- MariaDB Database

**Internet Connection**
- No internet connection required, entirely on-premise

---
[Back to top](#enterprise-project)
<a id="live-demo"></a>
## 🔴 Live Demo

[Project Navigator Search all Projects Demo](https://youtu.be/WzBOvGLDSlY)

[Enola Asynchronous Record Unlocking Client Demo](https://youtu.be/aePvmlm38h4)

---
[Back to top](#enterprise-project)
<a id="results"></a>
## 📊 Results

- Eliminated manual searching through large project directory structures.
- Centralised project discovery into a searchable multi-user platform.
- Reduced the risk of conflicting edits or deletes through record locking.
- Automatically recovers abandoned locks without administrator intervention.
- Maintains lock-recovery availability through primary/backup failover.
- Provides controlled access through authentication and role-based administration.
- Keeps project data and infrastructure within the organisation's on-premises environment.

[Back to top](#enterprise-project)
<a id="project-status"></a>
## 🚦 Project Status

✅ Completed Project  

---
[Back to top](#enterprise-project)
<a id="author"></a>
## 👤 Author

David Egan

Sole Software Developer, Systems Designer, and Solutions Architect for the Multi-User Project Navigator Platform

<a href="https://www.linkedin.com/in/davidpatrickegan">LinkedIn</a> 
