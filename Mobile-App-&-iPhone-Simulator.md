# 📱 Mobile App & Interactive iPhone Simulator Guide
### **Team Innovation 27X7 — AI Agents & Intelligent Systems**

TravelMate AI provides a first-class mobile experience through two unified channels:
1. **Interactive iPhone 16 Pro Simulator**: Embedded directly inside the web platform, allowing judges and users to test the mobile app without downloading native binaries.
2. **Production React Native / Expo App (`/mobile`)**: A native iOS and Android application built with **Expo 52**, **Expo Router**, **NativeWind**, and **Lucide React Native**.

---

## 🎨 Mobile Design System

Strictly adhering to the **Team Innovation 27X7 Mobile Identity**:

| Token | Color Code | Purpose |
|:---|:---|:---|
| **Primary** | `#101B35` | Deep midnight navy for status bars, navigation accents, and hero cards |
| **Accent** | `#3478F6` | Electric blue for primary buttons, links, and waypoints |
| **Secondary** | `#19B9A5` | Travel teal for verified badges, currency totals, and positive states |
| **AI Purple** | `#7956F5` | AI Copilot branding, active tabs, and gradient glows |
| **Background** | `#F5F7FB` | Soft cloud-white canvas |
| **Cards** | `#FFFFFF` | Rounded `20px` corners, subtle borders (`#E2E8F0`), and soft shadows |
| **Buttons** | Rounded `14px` | Pill-shaped gradient buttons with active press states |

### 🎬 Micro-Interactions & Animation Specs:
* **Button Press Scale**: `0.97` spring over `120ms`.
* **Card Entrance**: `translateY(16px)` staggered over `350ms`.
* **Bottom Nav Icon Scale**: `1.15` bounce on active selection (`180ms`).
* **Favourite Heart Pop**: `300ms` SVG scale pulse.
* **Booking Success**: Checkmark spring bounce accompanied by celebratory confetti.
* **Copilot Typing Effect**: Character-by-character text stream with blinking cursor (`step-end`).

---

## 📱 The 8 Mobile Screen Flows

```mermaid
flowchart TD
    M1["01. Welcome / Splash Screen<br/><i>(Airplane Path & Logo)</i>"] --> M2["02. Home Dashboard<br/><i>(Greeting, Search, Carousel, Services)</i>"]
    
    M2 --> M3["03. Explore Destinations<br/><i>(India vs World Filters)</i>"]
    M2 --> M4["04. Holiday Packages<br/><i>(Tour Bundles & Mobility Fleet)</i>"]
    M2 --> M5["05. Cab, Car & Bike Rental<br/><i>(Sedan, Ertiga, Himalayan, Activa)</i>"]
    M2 --> M6["06. AI Travel Copilot<br/><i>(Voice Wave & Hindi/English Chat)</i>"]
    
    M4 --> M7["07. Instant Checkout & Payment<br/><i>(Coupon INNOVATION27X7 & UPI)</i>"]
    M5 --> M7
    M6 --> M7
    
    M7 --> M8["08. My Trips & Boarding Pass<br/><i>(Digital QR Pass & Budget Status)</i>"]
```

---

### Screen 1: Welcome / Splash Screen
* **Visuals**: Dark navy canvas (`#101D42`), rotating globe glow, animated airplane path, and TravelMate AI brand tagline.
* **Action**: One-tap "Explore Now" button with immediate transition into the Home Dashboard.

### Screen 2: Home Dashboard
* **Top Bar**: Profile avatar of **Ranjeet Kumar**, location indicator (`Dhanbad, Jharkhand 📍`), and notification bell with pulse indicator.
* **Search Bar**: Quick-tap search bar transitioning directly to the Explore tab.
* **AI Copilot Promo Banner**: Floating gradient card with live sparkles and quick chips:
  - `✈️ Dubai 10 Days`
  - `🚕 Ranchi Cab`
  - `🏖️ Goa Stays`
* **Quick Services Grid (Rounded 20px Cards)**:
  - 🌴 Holiday Deals
  - 🚕 Cabs (Outstation)
  - 🚗 Self Drive Cars
  - 🛵 Bike Rental
  - ✈️ Flights
  - 🏨 Luxury Hotels
* **Curated Packages Carousel**: Horizontal swipeable cards displaying trip duration, destination imagery, discount badges, and rating.
* **Top Destinations List**: Vertical destination cards with distance from Dhanbad (`140 km`, `1,850 km`, etc.) and interactive heart pop toggle.

### Screen 3: Explore Destinations
* **Segmented Control**: `All` | `Near Me` | `🇮🇳 India` | `🌍 World`.
* **Category Filters**: Hill Stations, Beaches, Heritage, Spiritual.
* **Real-Time Search**: Instant filtering over 37+ verified domestic and international cities.
* **Cards**: Daily estimated budget, best travel season, and 1-tap "Plan with AI" deep link.

### Screen 4: Holiday Packages
* **Content**: Bundled vacation packages including Dubai, Kerala, Golden Triangle, Kashmir, and Bali.
* **Inclusions Badge**: Transparent itemization of flights, hotels, breakfast, transfers, and sightseeing.

### Screen 5: Cab, Car & Bike Rental (Mobility Marketplace)
* **Categories**:
  - **Outstation & Local Cabs**: AC Maruti Dzire Sedan (₹12/km) and Maruti Ertiga 6-seater SUV (₹16/km) for Dhanbad to Ranchi/Kolkata airport transfers.
  - **Self-Drive Cars**: Compact & luxury SUVs with flexible daily rentals.
  - **Bike Rentals**: Royal Enfield Himalayan (₹1,400/day) and Honda Activa 6G (₹450/day) for Goa, Manali, and Ladakh routes.

### Screen 6: AI Travel Copilot
* **Interactive Chat**: Natural conversational interface with context-aware responses.
* **Bilingual Switch**: Instant toggle between English (`EN`) and Hindi (`हिन्दी`).
* **Voice Waveform**: Visual microphone listening state with audio pulse.
* **In-Chat Booking**: Generates booking cards right inside the chat bubble for instant checkout.

### Screen 7: Instant Booking & UPI Checkout
* **Lead Traveler Details**: Pre-filled with verified passenger data.
* **Coupon Discount**: Automatically applies promo code `INNOVATION27X7` for an instant ₹1,500 discount.
* **Payment Selector**: One-click UPI (Google Pay, PhonePe, Paytm), Credit Card, or TravelMate Wallet balance.
* **Confirmation Voucher**: Emits an animated checkmark modal with PNR issuance.

### Screen 8: My Trips & Boarding Pass
* **Active Itinerary**: Dubai Adventure (10 Days) card with departure countdown (*11 Days Away*).
* **Digital Boarding Pass Modal**: Emirates EK 571 CCU ➔ DXB with seat allocation (12A Window), gate B14, and scannable QR code.
* **Budget Status Meter**: Progress bar illustrating budget utilization (₹97,000 / ₹1,20,000 allocated).

---

## 🛠️ Running the Standalone Mobile App (Expo)

```bash
cd mobile
npm install
npm run start
```

* Press `i` to open in **iOS Simulator**
* Press `a` to open in **Android Emulator**
* Open **Expo Go** on your physical iPhone or Android device and scan the terminal QR code.
