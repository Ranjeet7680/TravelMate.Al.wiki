# 🖥️ Complete 18-Screen Web Platform Guide
### **Team Innovation 27X7 — AI Agents & Intelligent Systems**

The TravelMate AI web platform is built with **React 19**, **TypeScript 5.7**, and **Tailwind CSS v4**. It features 18 distinct application screens designed with a modern, high-contrast, card-based interface (`#F5F7FC` cloud-white background, `#101D42` midnight navy text, `#7956F5` AI purple accents, and `#3478F6` ocean blue buttons).

---

## 🗺️ Screen Catalog & Capabilities

```mermaid
flowchart TD
    S01["01. Welcome / Splash Screen"] --> S02["02. Onboarding & Preferences"]
    S02 --> S03["03. Landing Page"]
    S03 --> S04["04. Authentication (Login / Sign Up)"]
    S04 --> S05["05. User Dashboard"]

    subgraph Core_Workspace ["Core Travel Operations"]
        S05 --> S06["06. AI Travel Copilot (Chat & Voice)"]
        S05 --> S07["07. Trip Planning Wizard"]
        S05 --> S08["08. Flight Search & GDS Pricing"]
        S05 --> S09["09. Hotel Search & Booking"]
        S05 --> S10["10. Destination Explorer (37+ Hubs)"]
        S05 --> S11["11. Itinerary Management (Day 1-10)"]
        S05 --> S12["12. Budget & Expense Manager"]
        S05 --> S13["13. Visa & Document Verification"]
        S05 --> S14["14. Payment & Instant Checkout"]
        S05 --> S15["15. My Trips & Travel Wallet"]
        S05 --> S16["16. Voice AI Assistant & Emergency SOS"]
        S05 --> S17["17. User Profile & Settings"]
        S05 --> S18["18. Innovation 27X7 Admin Portal"]
    end
```

---

### Screen 01: Welcome / Splash Screen
* **Purpose**: Premium initial entry experience.
* **UI Components**: Animated 3D rotating globe, TravelMate AI animated typography, airplane trajectory curve, tagline: *"Your world. Your journey. Your AI copilot."*, and quick entrance button.

### Screen 02: Onboarding & Preferences
* **Purpose**: Capture traveler profile to tailor agent heuristics.
* **Configurable Parameters**: Default currency (`INR`, `USD`, `EUR`, `AED`), preferred travel style (Backpacker, Balanced, Luxury), dietary constraints (Vegetarian, Halal, Jain), and preferred flight cabin (Economy, Premium Economy, Business).

### Screen 03: Landing Page
* **Purpose**: Conversion-focused storefront.
* **UI Components**: Hero search widget, value proposition metrics (42% higher conversion, 13 active agents counter), trending holiday packages carousel, and traveler testimonials.

### Screen 04: Login & Registration
* **Purpose**: Frictionless authentication.
* **Features**: One-click demo sign-in pre-configured for lead traveler **Ranjeet Kumar**, Google OAuth, GitHub OAuth, and password recovery.

### Screen 05: User Dashboard (Master Command Center)
* **Purpose**: Centralized operational overview.
* **UI Components**:
  - Greeting header: `"Hello, Ranjeet! 👋"` with dynamic countdown to Dubai departure.
  - Hero Trip Banner: High-resolution Dubai cityscape with start/end dates, route (`Dhanbad via CCU/IXR ➔ DXB`), budget progress bar, and 1-click itinerary deep link.
  - Animated stat counters: Saved Flights (3), Shortlisted Hotels (4), Trip Duration (10 Days), Total Budget (₹97,000).
  - Quick action launchpad: Plan with AI, Book Flight, Book Hotel, Create Itinerary, Check Visa.
  - Curated destination cards with instant wishlist heart toggles.

### Screen 06: AI Travel Copilot
* **Purpose**: Natural language trip orchestration.
* **Capabilities**:
  - Live chat stream with real-time character typing animation and blinking cursor.
  - Web Speech API integration: Speech-to-text microphone with audio wave pulse.
  - Text-to-speech engine: Multilingual vocal response playback.
  - Swarm monitor panel showing real-time latency (avg 24ms) and status for all 13 agents.
  - Action cards embedded in messages with direct buttons to reserve trips or inspect itineraries.

### Screen 07: Trip Planning Wizard
* **Purpose**: Multi-step structured itinerary generator.
* **Steps**: Destination selector ➔ Date picker ➔ Party size ➔ Budget tier calculation ➔ Agent consensus generation.

### Screen 08: Flight Search & Booking
* **Purpose**: Amadeus GDS price comparison.
* **Features**: CCU Kolkata & IXR Ranchi departure options, layover filters, airline sorting (Emirates, IndiGo, Air India), baggage rules, and seat selection preview.

### Screen 09: Hotel Search & Stays
* **Purpose**: Accommodation booking engine.
* **Features**: Star ratings, TripAdvisor score badges, proximity to landmark filters (e.g. Burj Khalifa view), complimentary breakfast indicators, and instant room reservation.

### Screen 10: Destination Explorer (37+ Hubs)
* **Purpose**: Comprehensive tourism directory.
* **Coverage**:
  - **Indian Local & Domestic Hubs**: Dhanbad, Ranchi, Deoghar, Jamshedpur, Netarhat, Betla, Kolkata, Darjeeling, Bodh Gaya, Varanasi, Agra, Jaipur, Udaipur, Goa, Kerala, Ooty, Manali, Ladakh, Sikkim, Meghalaya, Andaman.
  - **International Gateways**: Dubai, Singapore, Bali, Bangkok, Tokyo, Paris, Swiss Alps, London, Rome, Maldives, New York.
* **Filters**: Distance from Dhanbad (km), estimated daily cost, best travel season, cuisine, and visa rules.

### Screen 11: Itinerary Management (Day 1 – 10)
* **Purpose**: Granular day-by-day scheduler.
* **Features**: Hourly timeline (09:00 AM Burj Khalifa At The Top, 12:30 PM Lunch at Dubai Mall, 02:00 PM Aquarium, 05:00 PM Fountain Show), interactive map coordinates, weather forecast card, and day-switch tabs.

### Screen 12: Budget & Expense Manager
* **Purpose**: Financial transparency.
* **Features**: Category allocation breakdown (Flights ₹32.5k, Hotels ₹40.5k, Activities ₹24k), budget progress ring, multi-currency converter, and expense logging modal.

### Screen 13: Visa & Documents
* **Purpose**: Travel compliance and locker.
* **Features**: IATA Timatic verification, 6-month passport expiry check, required checklist (passport scan, photographs, bank statement), eVisa processing countdown, and PDF export.

### Screen 14: Payment & Instant Checkout
* **Purpose**: Secure transaction processing.
* **Features**: Fare itemization, coupon code entry (`INNOVATION27X7` for ₹1,500 discount), UPI payment simulator (Google Pay, PhonePe, Paytm), and instant receipt generation.

### Screen 15: My Trips & Travel Wallet
* **Purpose**: Post-booking itinerary and asset vault.
* **Features**: Digital Boarding Passes with scannable QR codes, PNR status lookup, flight countdown timer, and TravelMate Coins wallet balance (₹4,500 credits).

### Screen 16: Voice Assistant & Emergency SOS
* **Purpose**: 24/7 in-trip safety guardian.
* **Features**: Multilingual voice conversation, one-tap emergency SOS broadcast, Indian embassy direct dialer, nearest hospital address, and consular safety guide.

### Screen 17: User Profile & Settings
* **Purpose**: Identity and account preferences.
* **Features**: Verified passport details, home city configuration, language toggle, and UI theme selector (Light / Dark).

### Screen 18: Innovation 27X7 Admin Portal
* **Purpose**: Platform telemetry and operational insights.
* **Metrics**: Agent swarm health monitors, API request volume, average response latency, booking fulfillment logs, and GDS error logs.
