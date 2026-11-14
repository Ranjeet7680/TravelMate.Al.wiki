# 🤖 Autonomous 13-Agent Swarm Architecture
### **Team Innovation 27X7 — AI Agents & Intelligent Systems**

TravelMate AI is engineered on an autonomous, asynchronous multi-agent orchestration architecture. Instead of relying on a monolithic prompt, tasks are decomposed and assigned across **13 specialized domain agents** that run concurrently and negotiate a structured travel consensus.

---

## 🏛️ Swarm Topology & Hierarchy

```mermaid
graph TD
    UserQuery["🗣️ User Natural Language / Voice Prompt"] --> Orchestrator["🧠 Master Orchestrator Agent<br/><i>(Intent Extraction, Slot Filling, Task Graph)</i>"]

    subgraph Planning_Cluster ["Trip Architecture Cluster"]
        Orchestrator --> Planner["🗺️ Travel Planner Agent"]
        Orchestrator --> Dest["🧭 Destination Agent"]
        Orchestrator --> Weather["🌤️ Weather & Seasonality Agent"]
    end

    subgraph Booking_Cluster ["Inventory & GDS Cluster"]
        Orchestrator --> Flight["✈️ Flight Strategist Agent"]
        Orchestrator --> Hotel["🏨 Hotel Booking Agent"]
        Orchestrator --> Pack["🎒 Holiday Package Agent"]
        Orchestrator --> Mobility["🚕 Mobility & Rental Agent"]
    end

    subgraph Compliance_Cluster ["Rules & Financial Cluster"]
        Orchestrator --> Budget["💰 Budget & Expense Agent"]
        Orchestrator --> Visa["🛂 Visa & Document Agent"]
        Orchestrator --> Fulfillment["🎟️ Booking Fulfillment Agent"]
    end

    subgraph Assist_Cluster ["Safety & Interaction Cluster"]
        Orchestrator --> Voice["🎙️ Multilingual Voice Agent"]
        Orchestrator --> SOS["🛡️ 24/7 Emergency SOS Agent"]
        Orchestrator --> Recom["⭐ Smart Recommendation Agent"]
    end
```

---

## 📋 The 13 Specialized AI Agents

### 1. 🧠 Master Orchestrator Agent
* **Role**: Ingests multimodal user input (text, speech, filters), performs entity extraction (`origin`, `destination`, `dates`, `budget`, `travelers`), and orchestrates execution graphs across sub-agents.
* **Consensus Engine**: Aggregates responses from inventory and compliance agents, resolving budget or timing conflicts before rendering the final recommendation.

### 2. 🗺️ Travel Planner Agent
* **Role**: Constructs structured 10-day day-by-day master itineraries.
* **Logic**: Balances daily pacing (Morning, Afternoon, Evening slots), calculates realistic travel times between sightseeing points, and groups attractions by geographical proximity.

### 3. ✈️ Flight Strategist Agent
* **Role**: Searches, compares, and ranks round-trip and multi-city flights.
* **GDS Integration**: Evaluates departure airports (e.g., CCU Kolkata, IXR Ranchi for Jharkhand travelers), compares airlines (Emirates, IndiGo, Air India), layover durations, and refundable fare options.

### 4. 🏨 Hotel Booking Agent
* **Role**: Filters accommodation based on user budget, traveler type (solo, couple, family), and proximity to attractions (e.g., Downtown Dubai, Burj Khalifa views, beachfront resorts).

### 5. 🧭 Destination Agent
* **Role**: Deep localized knowledge engine covering **37+ destinations** across India (Jharkhand, Bihar, Bengal, Rajasthan, Goa, Kerala, Ladakh) and global hubs (Dubai, Paris, Bali, Singapore, Tokyo).
* **Metadata**: Delivers best season, daily living expenses, authentic cuisine, and regional cultural etiquette.

### 6. 💰 Budget & Expense Agent
* **Role**: Dynamic financial modeling across flight fares, accommodation, food, local transport, visa fees, and emergency contingency buffers.
* **Multi-Currency Engine**: Live conversions across `INR (₹)`, `USD ($)`, `EUR (€)`, `AED (AED)`, and `GBP (£)`.

### 7. 🛂 Visa & Document Agent
* **Role**: Real-time entry regulation checks based on **IATA Timatic** rules.
* **Validation**: Validates 6-month passport expiry rules, transit visa requirements, pre-arranged eVisa eligibility, and required documents.

### 8. 🚕 Mobility & Rental Agent
* **Role**: Coordinates local and outstation transportation.
* **Fleet Management**: Outstation AC cabs (Dzire Sedan, Ertiga 6-seater), self-drive cars, and bike rentals (Royal Enfield Himalayan, Activa 6G) with per-km and per-day pricing.

### 9. 🎟️ Booking Fulfillment Agent
* **Role**: Processes checkout confirmations, applies promo codes (`INNOVATION27X7`), simulates UPI/Card payments, and generates verified PNR codes and digital QR boarding passes.

### 10. 🎙️ Multilingual Voice Agent
* **Role**: Speech-to-text and text-to-speech engine supporting natural conversation in English and Hindi. Features live audio waveform visualization.

### 11. 🛡️ 24/7 Emergency SOS Agent
* **Role**: Safety copilot linking travelers to Indian embassy hotlines, nearest multi-specialty hospitals, local police, and 24/7 Team Innovation 27X7 emergency concierge support.

### 12. 🎒 Holiday Package Agent
* **Role**: Curates bundled packages (flight + hotel + transfers + sightseeing) for honeymoons, family holidays, and weekend getaways.

### 13. 🌤️ Weather & Seasonality Agent
* **Role**: Predicts seasonal temperature ranges, monsoon alerts, and historical crowds to recommend the optimal month of visit.

---

## ⚡ Parallel Consensus Sequence

```mermaid
sequenceDiagram
    autonumber
    actor User as Traveler
    participant Orch as Master Orchestrator
    participant Flight as Flight Agent
    participant Hotel as Hotel Agent
    participant Visa as Visa Agent
    participant Budget as Budget Agent
    participant Fulfillment as Booking Fulfillment

    User->>Orch: "Plan 10 days in Dubai from Dhanbad for ₹97,000"
    par Concurrent Inquiries
        Orch->>Flight: Search flights CCU/IXR ➔ DXB
        Orch->>Hotel: Shortlist 4-Star Downtown stays
        Orch->>Visa: Verify Indian Passport rules (UAE)
    end
    Flight-->>Orch: Emirates EK-571 (₹32,500 roundtrip)
    Hotel-->>Orch: Millennium Downtown (₹4,500/night)
    Visa-->>Orch: 30-Day Pre-arranged eVisa eligible
    Orch->>Budget: Validate combined total against ₹97,000
    Budget-->>Orch: ₹97,000 locked (Flights ₹32.5k, Hotel ₹40.5k, Sights ₹24k)
    Orch-->>User: Structured recommendation card + Day 1 schedule
    User->>Fulfillment: Clicks "Confirm & Issue Ticket"
    Fulfillment-->>User: PNR EK-948123 + Digital Boarding Pass
```
