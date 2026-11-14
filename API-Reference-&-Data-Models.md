# 🔌 REST API & Data Schemas Reference
### **Team Innovation 27X7 — AI Agents & Intelligent Systems**

The TravelMate AI backend is developed using **FastAPI (Python 3.11)** with asynchronous request handlers, Pydantic data schemas, and high-performance in-memory caching backed by structured CSV databases.

* **Base URL**: `http://localhost:8000/api`
* **Interactive Swagger UI**: `http://localhost:8000/docs`
* **OpenAPI Specification**: `http://localhost:8000/openapi.json`

---

## 📡 Complete REST Endpoints Table

| Category | Method | Endpoint | Description |
|:---|:---:|:---|:---|
| **Health & Swarm** | `GET` | `/api/health` | Service status, timestamp, and swarm telemetry |
| | `GET` | `/api/agents` | Status, current activity, and latency of all 13 AI agents |
| **Copilot & AI** | `POST` | `/api/copilot/chat` | Main conversational copilot prompt processing |
| | `POST` | `/api/copilot/voice` | Audio transcription and voice response synthesis |
| **Destinations** | `GET` | `/api/destinations` | Full catalog of 37+ Indian and global destinations |
| | `POST` | `/api/destinations/search` | Query destinations by state, country, or budget |
| | `GET` | `/api/destinations/{id}` | Detailed guide, cuisine, seasonal weather, and visa |
| **Holiday Packages** | `GET` | `/api/packages` | List all curated domestic and international packages |
| | `POST` | `/api/packages/search` | Filter packages by duration, category, and budget |
| | `GET` | `/api/packages/{id}` | Package highlights, hotel grade, and inclusions |
| | `POST` | `/api/packages/{id}/book` | Reserve a holiday package and generate booking record |
| **Mobility & Fleet** | `GET` | `/api/cabs` | Outstation and airport cab fleet (Sedan / SUV) |
| | `POST` | `/api/cabs/search` | Calculate route fares (e.g., Dhanbad to Ranchi Airport) |
| | `POST` | `/api/cabs/book` | Outstation cab booking with driver dispatch |
| | `GET` | `/api/rentals/cars` | Self-drive car rental options |
| | `GET` | `/api/rentals/bikes` | Bike rentals for Goa, Manali, Ladakh, and local hubs |
| | `POST` | `/api/rentals/book` | Reserve self-drive vehicle or scooter |
| **Sightseeing** | `GET` | `/api/sightseeing` | City sightseeing tours, monument entry passes |
| **Flights** | `POST` | `/api/flights/search` | Amadeus GDS query for roundtrip and one-way flights |
| **Hotels** | `POST` | `/api/hotels/search` | Accommodation query by star tier, amenities, budget |
| **Itinerary** | `GET` | `/api/itinerary/active` | Current active 10-day trip master plan |
| | `POST` | `/api/itinerary/generate` | Generate a new day-by-day itinerary via Planner Agent |
| **Visa & Compliance** | `POST` | `/api/visa/check` | IATA Timatic passport validity & eVisa verification |
| **Budget** | `POST` | `/api/budget/calculate` | Multi-currency financial expense modeling |
| **Bookings** | `GET` | `/api/bookings` | Retrieve user booking history and active vouchers |
| | `POST` | `/api/bookings/instant` | Issue verified PNR and digital boarding pass |
| **Notifications** | `GET` | `/api/notifications` | Real-time fare drop alerts and travel advisories |

---

## 📦 Pydantic Data Models

### 1. `DestinationItem`
```python
class DestinationItem(BaseModel):
    id: str
    name: str
    city: str
    state: str
    country: str
    region: str          # "India" | "Asia" | "Europe" | "Americas" | "Africa"
    type: str            # "Adventure" | "Beach" | "Culture" | "Nature" | "Religious" | "City"
    tag: str
    dailyBudgetINR: int
    bestSeason: str
    distanceDhanbadKm: int
    rating: float
    reviews: int
    image: str
    highlights: List[str]
    cuisine: str
    visa: str
```

### 2. `HolidayPackage`
```python
class HolidayPackage(BaseModel):
    id: str
    title: str
    category: str        # "Domestic" | "International" | "Weekend" | "Honeymoon" | "Family"
    type: str
    durationDays: int
    durationNights: int
    departureCity: str
    destinations: str
    priceINR: int
    originalPriceINR: int
    rating: float
    reviews: int
    image: str
    inclusions: str
    badge: Optional[str]
```

### 3. `MobilityOption`
```python
class MobilityOption(BaseModel):
    id: str
    category: str        # "Cab" | "Self-Drive Car" | "Bike Rental"
    service: str
    name: str
    capacity: str
    baseFareINR: int
    ratePerKmINR: int
    hourlyRateINR: int
    image: str
    features: str
    rating: float
```

### 4. `BookingConfirmation`
```python
class BookingConfirmation(BaseModel):
    bookingId: str
    pnr: str
    passengerName: str
    tripTitle: str
    origin: str
    destination: str
    dates: str
    totalPaidINR: int
    currency: str
    bookingDate: str
    paymentMethod: str   # "UPI" | "Card" | "NetBanking"
    status: str          # "Confirmed" | "Pending" | "Completed"
```

---

## 🗄️ Structured Dataset Catalogs (`/datasets`)

* `destinations_expanded.csv`: 37+ verified destinations with coordinates, seasons, budgets, and cuisine.
* `holiday_packages.csv`: 8 domestic & international curated tours.
* `cabs_and_rentals.csv`: Cabs, self-drive vehicles, and motorbikes with pricing metrics.
* `sightseeing_tours.csv`: Attraction passes and curated city tours.
* `flights.csv`: Simulated Amadeus GDS airfare schedules.
* `hotels.csv`: Shortlisted properties with amenities and pricing tiers.
* `visa_data.csv`: IATA Timatic rules for Indian passport holders.
