# Backend Service & API

The backend is the central brain of the Earthquake Alarm System. It is responsible for ingesting high-frequency data from IoT nodes, managing the device registry, and executing the earthquake detection algorithm in real-time.

## 🛠 Technology Stack

This service is built using modern, high-performance Python standards:

* **Core Framework:** [FastAPI](https://fastapi.tiangolo.com/) (Python 3.11)
* **Database:** PostgreSQL 15
* **ORM:** SQLAlchemy (Async/Sync)
* **Containerization:** Docker & Docker Compose
* **Documentation:** OpenAPI / Swagger (Auto-generated)

---

## 🧠 The Earthquake Detection Algorithm

The core value of this API lies in its ability to filter noise from actual seismic events using a distributed consensus logic.

The logic is implemented in the `/alerts/{zone_id}` endpoint:

1.  **Time Window:** The system looks at measurements received in the last **5 seconds** (`ALERT_TIME_WINDOW_SECONDS`).
2.  **Threshold:** It counts how many *distinct* active devices in the specific Zone have reported high vibration values.
3.  **Trigger:** If **more than 10 devices** (`ALERT_THRESHOLD`) report data simultaneously, the Zone status is flagged as **ALERT**.

> *Note: These constants are defined in `main.py` and can be adjusted based on sensor sensitivity.*

---

## 💾 Data Model

The database schema is designed to track devices and their geographic context.

| Entity | Description | Relationships |
| :--- | :--- | :--- |
| **Zone** | A geographic area (City, District). | One Zone contains many Misurators. |
| **Misurator** | The physical ESP32 device. Can be `Active` or `Inactive`. | Belongs to a Zone. Generates Misurations. |
| **Misuration** | A single vibration data point with a timestamp. | Linked to a specific Misurator. |

---

## 🚀 Setup & Installation

You can run the backend in two ways: via Docker (Production/Easy) or locally (Development).

### Option A: Docker (Recommended)
This launches the API, the Database, and the PgAdmin interface automatically.

```bash
# 1. Navigate to the api folder
cd api

# 2. Build and Start services
docker compose up --build
```
**Services Access:**
* **Backend API:** `http://localhost:8000`
* **Swagger Docs:** `http://localhost:8000/docs`
* **PgAdmin (DB UI):** `http://localhost:8080`
    * *Email:* `admin@example.com`
    * *Password:* `admin`

### Option B: Local Python Environment
Use this if you need to debug the Python code or run migrations manually.

**Prerequisites:** Python 3.11 installed and a running PostgreSQL instance.

```bash
# 1. Create Virtual Env
cd api
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# 2. Install Dependencies
pip install -r requirements.txt

# 3. Configure Env (Linux/Mac)
export DATABASE_URL="postgresql://developer:password@localhost:5432/monitoraggio_db"

# 4. Run Server
uvicorn src.main:app --reload
```
## 📡 API Endpoints Reference

Here is a summary of the main capabilities. For full details and payload examples, use the **Swagger UI**.

### 🌍 Zones & Devices
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/zones/` | List all monitored zones. |
| `POST` | `/zones/` | Create a new zone. |
| `POST` | `/misurators/` | Register a new ESP32 device in a zone. |
| `PUT` | `/misurators/{id}/activate` | Remotely activate a sensor. |
| `PUT` | `/misurators/{id}/deactivate` | Remotely deactivate a sensor (maintenance). |

### 📉 Data & Alerts
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| **`POST`** | **`/misurations/`** | **Ingest vibration data from IoT nodes.** |
| **`GET`** | **`/alerts/{zone_id}`** | **Check if a specific zone is under seismic alert.** |
| `GET` | `/stats/zones` | Get aggregated statistics per zone. |
| `GET` | `/stats/misurators/{id}` | Get performance stats for a specific device. |

### ⚙️ System
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Healthcheck for k8s/docker orchestration. |
| `GET` | `/` | Root banner info. |

---

## 🔧 Environment Variables

Configuration for `docker-compose.yml` or local `.env`.

| Variable | Default Value | Description |
| :--- | :--- | :--- |
| `DATABASE_URL` | `postgresql://...@postgres:5432/...` | Full SQLAlchemy Connection String. |
| `POSTGRES_DB` | `monitoraggio_db` | Database Name. |
| `POSTGRES_USER` | `developer` | Database User. |
| `POSTGRES_PASSWORD` | `password` | Database Password. |