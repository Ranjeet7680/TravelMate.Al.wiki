# 🚀 Deployment Guide & Vultr Cloud Compute Setup
### **Team Innovation 27X7 — AI Agents & Intelligent Systems**

This guide provides step-by-step instructions for running TravelMate AI locally, containerizing with Docker, and deploying on **Vultr Cloud Compute** for the **HackGlobal 2026** submission.

---

## 💻 1. Local Development Setup

### System Prerequisites
* **Node.js**: `v18.0+` or `v20.0+`
* **Python**: `3.10+` or `3.11+`
* **Package Managers**: `npm`, `pip`
* **Git**

### A. Clone Repository
```bash
git clone https://github.com/Ranjeet7680/TravelMate.Al.git
cd TravelMate.Al
```

### B. Run FastAPI Backend (Port 8000)
```bash
cd backend
python -m venv venv

# Windows (PowerShell)
.\venv\Scripts\activate

# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
python main.py
```
* **API Server**: `http://localhost:8000`
* **Interactive Docs**: `http://localhost:8000/docs`

### C. Run Desktop Web Platform (Port 3000)
```bash
cd frontend
npm install
npm run dev
```
* Open your browser at: `http://localhost:3000`

### D. Run Mobile App (Expo)
```bash
cd mobile
npm install
npm run start
```
* Press `i` for iOS Simulator
* Press `a` for Android Emulator
* Scan QR with **Expo Go** on your physical phone.

---

## 🐳 2. Containerized Deployment (Docker)

### Build and Run with Docker Compose
```bash
# From project root
docker compose up --build -d
```

### Or Build Individual Containers:

#### Backend Container:
```bash
cd backend
docker build -t travelmate-backend:latest .
docker run -d -p 8000:8000 --name travelmate-api travelmate-backend:latest
```

#### Frontend Web Container:
```bash
cd frontend
docker build -t travelmate-frontend:latest .
docker run -d -p 3000:80 --name travelmate-web travelmate-frontend:latest
```

---

## ☁️ 3. Deploying Live on Vultr (HackGlobal 2026)

Follow these steps to deploy on Vultr using your hackathon cloud credits:

### Step 1: Deploy a Vultr Cloud Compute Instance
1. Log in to your [Vultr Customer Portal](https://my.vultr.com/).
2. Click **Deploy +** ➔ **Deploy New Server**.
3. Choose **Cloud Compute - Shared CPU**.
4. **Server Location**: Select the closest region (e.g., Mumbai, Singapore, Frankfurt, or New York).
5. **Server Image**: Select **Ubuntu 24.04 LTS x64** or **Docker on Ubuntu** from the Marketplace Apps.
6. **Server Plan**: Regular Performance (e.g. 2 vCPU, 4 GB RAM, 80 GB SSD — eligible with your $200 credits).
7. Enter Server Hostname: `travelmate-ai`.
8. Click **Deploy Now**.

### Step 2: Connect to your Server
```bash
ssh root@<YOUR_VULTR_SERVER_IP>
```

### Step 3: Install Docker & Docker Compose (if not pre-installed)
```bash
apt-get update && apt-get install -y git curl docker.io docker-compose
systemctl start docker
systemctl enable docker
```

### Step 4: Clone the TravelMate AI Repository
```bash
git clone https://github.com/Ranjeet7680/TravelMate.Al.git
cd TravelMate.Al
```

### Step 5: Configure Environment
```bash
# Create backend .env if using external LLM keys
cat << 'EOF' > backend/.env
LLM_BASE_URL=https://api.openai.com/v1
LLM_API_KEY=your_api_key_here
LLM_MODEL=gpt-4o-mini
EOF
```

### Step 6: Start Services
```bash
# Launch production containers
docker compose up -d --build
```

### Step 7: Verify Live Access
* Web Interface: `http://<YOUR_VULTR_SERVER_IP>:3000`
* REST API: `http://<YOUR_VULTR_SERVER_IP>:8000/docs`

Submit this public Vultr URL on the HackGlobal submission portal before the deadline!

---

## 🔐 Environment Variables Reference

| Variable | Default Value | Description |
|:---|:---|:---|
| `PORT` | `8000` | Port for the FastAPI backend ASGI server |
| `LLM_BASE_URL` | `https://api.openai.com/v1` | OpenAI-compatible inference endpoint |
| `LLM_API_KEY` | *(Optional)* | API key for external LLM inference |
| `LLM_MODEL` | `gpt-4o-mini` | Target model for reasoning and planning |
| `CORS_ORIGINS` | `*` | Allowed CORS origins for web and mobile clients |

---

## 🌐 4. Live HackGlobal 2026 Deployment Details

TravelMate AI is live on Vultr Cloud Compute:

* **Live Demo URL**: [http://65.20.72.238](http://65.20.72.238)
* **API Health Check**: [http://65.20.72.238/api/health](http://65.20.72.238/api/health)
* **OpenAPI Interactive Documentation**: [http://65.20.72.238/docs](http://65.20.72.238/docs)
* **13-Agent Swarm Registry**: [http://65.20.72.238/api/agents](http://65.20.72.238/api/agents)

### Instance Infrastructure
* **Provider**: Vultr Cloud Compute (High Performance)
* **Location**: Mumbai, India (APAC)
* **IP Address**: 65.20.72.238
* **Specs**: 4 vCPUs, 12,288 MB RAM, 260 GB NVMe
* **OS**: Ubuntu 26.10 / 24.04 LTS x64
* **Container**: Docker image 	ravelmate:latest mapping port 80:8000 (serving React 19 Frontend SPA and FastAPI Backend simultaneously)

---

## 🛡️ 5. WireGuard VPN Server Setup (Challenge)

In accordance with the HackGlobal Vultr challenge, a WireGuard VPN server was configured on the instance:

1. **Kernel Forwarding**:
   `ash
   sysctl -w net.ipv4.ip_forward=1
   `
2. **WireGuard Service**:
   * Listening on UDP 51820
   * Virtual subnet: 10.8.0.0/24 (Server 10.8.0.1, Client 10.8.0.2)
   * NAT Masquerade on enp1s0 via iptables
   * UFW open: ufw allow 51820/udp
3. **Client Configuration & QR Code**:
   * Scannable QR code generated via qrencode for instant import in the WireGuard mobile app.
