# 🚨 Incident Management System (IMS)

A scalable and resilient **Incident Management System (IMS)** built as part of the Zeotap Engineering Challenge. The system is designed to handle high-throughput signal ingestion, enforce structured incident workflows, and ensure reliable resolution with mandatory Root Cause Analysis (RCA).

---

## 📐 System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    FRONTEND (React)                     │
│     Dashboard │ Signal Logs │ RCA Submission UI         │
└─────────────────────┬───────────────────────────────────┘
                      │ HTTP/REST
┌─────────────────────▼───────────────────────────────────┐
│                 BACKEND (FastAPI)                       │
│                                                        │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │  Signal     │  │  Workflow    │  │  Metrics &    │  │
│  │  Processor  │  │  Engine      │  │  Health       │  │
│  │ (Debounce)  │  │ (State FSM)  │  │  Monitoring   │  │
│  └─────────────┘  └──────────────┘  └───────────────┘  │
└────────────────────────────────────────────────────────┘
                      │
        ┌─────────────┼──────────────┬───────────────────┐
        │             │              │                   │
   ┌──────────┐  ┌──────────┐  ┌───────────────────┐
   │ MongoDB  │  │  Redis   │  │  In-Memory Store  │
   │ (NoSQL)  │  │ (Cache)  │  │  (Signal Buffer)  │
   └──────────┘  └──────────┘  └───────────────────┘
```

---

## 🚀 Getting Started

### 🔧 Prerequisites

* Docker & Docker Compose
* Node.js (v18 or higher)
* Python (3.11 or higher)

---

### ▶️ Run Using Docker

```bash
git clone https://github.com/yash-git-hubb/ZEOTAP_YASH_DHAKATE
cd ZEOTAP_YASH_DHAKATE
docker-compose up --build
```

**Access the application:**

* Frontend → http://localhost:3000
* Backend → http://localhost:8000
* API Docs → http://localhost:8000/docs

---

### 💻 Run Locally (Without Docker)

```bash
# Start Backend
cd backend
pip install -r requirements.txt
uvicorn main:app --reload

# Start Frontend
cd frontend
npm install
npm start
```

---

## 🏗️ Technology Stack

| Layer      | Technology     | Purpose                          |
| ---------- | -------------- | -------------------------------- |
| Frontend   | React          | Interactive UI with live updates |
| Backend    | FastAPI        | High-performance async APIs      |
| Cache      | Redis          | Fast data access                 |
| Database   | MongoDB        | Flexible NoSQL storage           |
| Deployment | Docker Compose | Containerized environment        |

---

## 📡 API Reference

| Method | Endpoint                      | Description              |
| ------ | ----------------------------- | ------------------------ |
| POST   | `/api/ingest`                 | Submit a new signal      |
| GET    | `/api/work-items`             | Fetch all incidents      |
| GET    | `/api/signals/raw`            | Retrieve raw signal logs |
| PATCH  | `/api/work-items/{id}/status` | Update incident state    |
| GET    | `/api/throughput`             | Get system throughput    |
| GET    | `/health`                     | Health check endpoint    |

---

## ⚙️ Core Features

### 🔁 Signal Deduplication

Multiple signals for the same component within a short time window are grouped into a single incident to avoid alert flooding.

---

### 🔄 Incident Workflow Engine

Each incident follows a strict lifecycle:

```
OPEN → INVESTIGATING → RESOLVED → CLOSED
```

* Invalid transitions are rejected
* Closure requires RCA completion

---

### 📝 Mandatory Root Cause Analysis (RCA)

Incidents cannot be closed unless the following details are provided:

* Start & End timestamps
* Root cause category
* Fix implemented
* Preventive measures

---

### ⚡ High Throughput Handling

* In-memory buffering ensures system stability during traffic spikes
* Prevents failures due to slow database writes

---

### 📊 Observability

* `/health` endpoint for system status
* Real-time throughput metrics (signals/sec)
* Full audit trail of incoming signals

---

### ⏱️ MTTR Calculation

Mean Time To Repair (MTTR) is computed automatically:

```
MTTR = end_time - start_time
```

---

### 🚨 Alert Prioritization

| Priority | Scenario             | Response Time |
| -------- | -------------------- | ------------- |
| P0       | Critical failures    | Immediate     |
| P1       | Major service issues | < 30 minutes  |
| P2       | Minor degradation    | < 2 hours     |

In real-world systems:

* P0 → PagerDuty / OpsGenie
* P1 → Slack alerts
* P2 → Ticketing systems

---

### 📈 Scalability Strategy (10K signals/sec)

For production-scale systems:

* Apache Kafka for distributed ingestion
* Redis Streams for lightweight streaming
* MongoDB indexing for fast queries
* Time-series collections for analytics

---

## 🧪 Test Data Simulation

```bash
python3 backend/sample_data.py
```

Simulates:

* Database outage (P0)
* Cache failure (P1)
* API errors (P2)

---

## 🔐 Security & Reliability

* CORS enabled for frontend-backend communication
* Input validation via Pydantic
* Mandatory RCA ensures audit compliance
* Containerized deployment for isolation

---

## 📁 Project Structure

```
ZEOTAP_YASH_DHAKATE/
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   ├── Dockerfile
│   └── app/
│       ├── routes/
│       ├── models/
│       └── services/
├── frontend/
│   ├── src/
│   ├── Dockerfile
│   └── package.json
├── docker-compose.yml
└── README.md
```

---

## 👨‍💻 Author

**Yash Dhakate**
📧 [yashmdhakate@gmail.com](mailto:yashmdhakate@gmail.com)
🔗 https://github.com/yash-git-hubb/ZEOTAP_YASH_DHAKATE
