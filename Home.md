# TravelMate AI — Official Project Wiki
### **Team Innovation 27X7 — AI Agents & Intelligent Systems**

Welcome to the official technical and design wiki for **TravelMate AI** (`TravelMate.Al`), developed by **Team Innovation 27X7** for **HackGlobal 2026**.

TravelMate AI is an autonomous, multi-agent virtual travel assistant and copilot designed to eliminate the fragmentation of modern trip planning. By orchestrating a coordinated swarm of **13 specialized AI agents**, the platform replaces dozens of disconnected websites (flights, hotels, visa portals, intercity cabs, itinerary planners, expense trackers) with a unified, conversational, and actionable travel ecosystem.


> [!TIP]
> 🌐 **Live HackGlobal 2026 Production Deployment on Vultr Cloud**:
> * **Live Web Application**: [http://65.20.72.238](http://65.20.72.238)
> * **Interactive OpenAPI Docs**: [http://65.20.72.238/docs](http://65.20.72.238/docs)
> * **Backend Swarm Health**: [http://65.20.72.238/api/health](http://65.20.72.238/api/health)
> * **Self-Hosted WireGuard VPN**: 65.20.72.238:51820 (UDP)

---


## 📑 Wiki Navigation Matrix

| Wiki Section | Description | Key Topics |
|:---|:---|:---|
| [🤖 **13-Agent Swarm Architecture**](AI-Agent-Swarm-Architecture) | Multi-agent coordination and consensus mechanics | Master Orchestrator, Amadeus GDS, IATA Timatic, Decision Graphs |
| [🖥️ **18 Web Screens Guide**](18-Screens-Web-Platform) | Detailed UI/UX walkthrough of all web modules | Dashboard, Copilot, Wizard, Flights, Hotels, Itineraries, Visa, Admin |
| [📱 **Mobile App & Simulator**](Mobile-App-&-iPhone-Simulator) | Cross-platform mobile UX and embedded simulator | Design System (`#101B35`, `#3478F6`), React Native, Expo 52, Micro-animations |
| [🔌 **REST API & Data Schemas**](API-Reference-&-Data-Models) | FastAPI backend endpoint definitions | 27 REST routes, Pydantic schemas, CSV database engines |
| [🚀 **Deployment & Vultr Guide**](Deployment-Guide-&-Vultr-Setup) | Local run instructions & cloud hosting | Docker, Vultr Cloud Compute, environment configuration |

---

## 🎯 The Core Vision

```mermaid
graph LR
    Input["🗣️ Natural Language / Voice Prompt<br/><i>'Plan a 10-day trip from Dhanbad to Dubai for ₹97,000'</i>"] --> Swarm["🤖 13-Agent Autonomous Swarm"]
    
    Swarm --> Out1["✈️ Amadeus Live Airfare Options"]
    Swarm --> Out2["🏨 Verified Hotel Shortlists"]
    Swarm --> Out3["🗺️ Paced Day-by-Day Master Schedule"]
    Swarm --> Out4["🛂 IATA Timatic Visa Verification"]
    Swarm --> Out5["🚕 Outstation Mobility & Cabs"]
    Swarm --> Out6["🎟️ PNR, Boarding Pass & QR Voucher"]
```

### Why TravelMate AI?
1. **Zero Context Switching**: Users can research, budget, configure visas, book flights, hire local cabs, and organize day-to-day schedules in a single session.
2. **Deterministic Financial Planning**: Live multi-currency budgets with price-lock tracking and no hidden conversion markups.
3. **Local & International Reach**: First-class support for Indian domestic travel (Jharkhand, Bihar, Bengal, Goa, Kerala, Himachal) alongside major worldwide tourism hubs (Dubai, Paris, Bali, Singapore, Tokyo).
4. **Dual Experience**: Complete 18-screen desktop command center paired with an interactive iPhone 16 Pro simulator and native React Native app.

---

## 📐 High-Level Architecture Overview

```mermaid
flowchart TD
    subgraph Client_Applications ["Client Tier"]
        DesktopWeb["🖥️ Desktop Web Platform (React 19 + TypeScript + Tailwind v4)"]
        Simulator["📱 Interactive iPhone 16 Pro Simulator (Embedded)"]
        MobileApp["📱 Standalone React Native Mobile App (Expo 52 + NativeWind)"]
    end

    subgraph API_Gateway ["API Gateway Tier (FastAPI)"]
        Gateway["FastAPI ASGI Server (Port 8000)"]
        CORS["CORS Middleware & Auth Layer"]
    end

    subgraph Agent_Core ["Autonomous Intelligence Tier (Python 3.11)"]
        Orchestrator["Master Orchestrator Engine"]
        Agents["13 Specialized Domain Agents"]
    end

    subgraph Storage ["Data & Services"]
        DB["Dynamic CSV Catalog (37+ Destinations, Fleet, Packages)"]
        GDS["Amadeus GDS / IATA Timatic API Connector"]
    end

    DesktopWeb --> Gateway
    Simulator --> Gateway
    MobileApp --> Gateway
    Gateway --> CORS
    CORS --> Orchestrator
    Orchestrator --> Agents
    Agents --> DB
    Agents --> GDS
```

---

## 👥 Team Innovation 27X7

* **Lead Architect & Developer**: Ranjeet Kumar
* **Project**: TravelMate AI (`TravelMate.Al`)
* **Event**: HackGlobal 2026
* **Repository**: [github.com/Ranjeet7680/TravelMate.Al](https://github.com/Ranjeet7680/TravelMate.Al)

Explore the sidebar links to dive deep into each component of the platform!
