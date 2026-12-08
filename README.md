# Smart Multi-Branch Career Skill Gap Detector

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Python_Stdlib_Only-brightgreen)](https://docs.python.org/3/library/http.server.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A zero-dependency web application built with Python's standard library (`http.server`) that compares an engineering student's current technical skills against target industry role benchmarks, computes a role readiness percentage, identifies missing skills, and renders a structured learning roadmap.

---

## Problem Statement

Engineering students preparing for internships and campus placements often struggle to gauge how closely their current skillset matches specific industry roles or what to learn next. Many existing tools are bloated or locked behind accounts.

**Skill Gap Detector** provides an instant, self-contained diagnostic engine that runs anywhere Python is installed—requiring zero third-party packages or API keys.

---

## Key Features

- **Multi-Branch Role Taxonomy (`roles.json`)**: Covers **3 engineering disciplines and 21 industry roles**:
  - **Computer Science (10 roles):** Python Developer, Backend Developer, Frontend Developer, Full Stack Developer, Data Analyst, Data Scientist, AI Engineer, DevOps Engineer, Cybersecurity Analyst, Cloud Engineer
  - **Mechanical (6 roles):** CAD Engineer, Design Engineer, Production Engineer, Maintenance Engineer, Thermal Engineer, Automobile Engineer
  - **ECE (5 roles):** Embedded Engineer, IoT Engineer, Signal Processing Engineer, Communication Engineer, Electronics Design Engineer
- **Automated Skill Gap Analysis**: Case-insensitive matching of comma-separated student skills against each role's required competencies.
- **Role Readiness Score**: Computes real-time match percentage (`0–100%`) and highlights exact missing skills.
- **Role-Specific Learning Roadmaps**: Renders a step-by-step curriculum tailored to the selected role.
- **Defensive Web Handling (`server.py`)**: Includes path normalization to prevent directory traversal on static assets and `html.escape()` sanitization on rendered output to mitigate XSS.

---

## Architecture & Workflow

```mermaid
flowchart LR
    A["Student Input (index.html)<br/>Branch, Role, Skills"] --> B["POST /analyze<br/>(server.py)"]
    B --> C[("roles.json<br/>3 Branches / 21 Roles")]
    C --> D["Skill Deficit &<br/>Readiness % Engine"]
    D --> E["Sanitized HTML Report<br/>(result.html)"]
```

---

## Technology Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Backend** | Python 3 (`http.server`, `urllib.parse`, `json`, `html`, `os`) | Static file serving, `/analyze` form handler, readiness scoring |
| **Data Store** | JSON (`roles.json`) | Role skill matrices and learning roadmaps |
| **Frontend** | HTML5, CSS3 (`index.html`, `result.html`, `style.css`) | Input form and diagnostic report view |

---

## Installation & Execution

### Prerequisites
- Python 3.8+ (no external packages or `.env` configuration required)

### Run Locally
```bash
git clone https://github.com/usha1101/skill-gap-detector.git
cd skill-gap-detector
python server.py
```

Open `http://localhost:8000` in your browser.

> **Configuration Note:** No external API keys or environment variables are required. The listening port defaults to `8000` (`PORT = 8000` in `server.py`).

---

## Application Screenshots

<p align="center">
  <img width="850" alt="Career Skill Gap Detector Form" src="https://github.com/user-attachments/assets/33f39d44-0684-4fda-b2d9-3fa88f6e442c" />
</p>

<p align="center">
  <img width="600" alt="Analysis Report and Match Score" src="https://github.com/user-attachments/assets/147fe8bb-0f00-48b5-92f0-ddb97ccc5f03" />
</p>

<p align="center">
  <img width="850" alt="Personalized Learning Roadmap" src="https://github.com/user-attachments/assets/473dff9d-f301-42ba-9fc8-05896d55e4b8" />
</p>

---

## Project Structure

```text
skill-gap-detector/
├── .gitignore       # Python cache ignore rules
├── LICENSE          # MIT License
├── README.md        # Project documentation
├── index.html       # Student branch/role/skill input form
├── result.html      # Diagnostic readiness & roadmap report template
├── roles.json       # Skill taxonomy & roadmaps (3 branches, 21 roles)
├── server.py        # Standard-library HTTP server & skill-gap analyzer
└── style.css        # UI styling
```

---

## Verification & Smoke Test

Verify HTTP routing and `/analyze` end-to-end without leaving a background process running:

```bash
python -c "
import threading, urllib.request, urllib.parse
from http.server import HTTPServer
import server
srv = HTTPServer(('127.0.0.1', 0), server.Handler)
port = srv.server_address[1]
threading.Thread(target=srv.serve_forever, daemon=True).start()
r1 = urllib.request.urlopen(f'http://127.0.0.1:{port}/')
data = urllib.parse.urlencode({'branch':'Computer Science','role':'AI Engineer','skills':'Python, Machine Learning'}).encode()
r2 = urllib.request.urlopen(urllib.request.Request(f'http://127.0.0.1:{port}/analyze', data=data, method='POST'))
body = r2.read().decode()
print('GET /:', r1.status, 'POST /analyze:', r2.status, 'Role rendered:', 'AI Engineer' in body)
srv.shutdown()
"
```

**Verified Output:**
```text
GET /: 200 POST /analyze: 200 Role rendered: True
```

---

## Author

**Ushashree M** — Computer Science & Engineering, REVA University  
GitHub: [@usha1101](https://github.com/usha1101)

---

## License

This project is licensed under the [MIT License](LICENSE).
