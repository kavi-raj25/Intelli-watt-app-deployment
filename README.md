# IntelliWatt — Sustainable Energy Monitoring & TNEB Bill Prediction

**Live Demo:** [View Live App on Vercel](https://intelli-watt-app-deployment-rho.vercel.app/)

**IntelliWatt** is a sustainable energy dashboard built for households in Tamil Nadu. It tracks daily cumulative electricity meter readings, breaks down appliance-level consumption, detects unusual usage spikes, and calculates bi-monthly (60-day) electricity bills aligned with the **Tamil Nadu Domestic LT-IA (TNEB / TNPDCL)** progressive tariff slabs.

---

## Features

- **User Authentication & Per-User Data:** Registration and login flow powered by `localStorage`, storing isolated per-user meter readings, CSV uploads, and preferences.
- **TNEB 60-Day Bi-Monthly Billing Engine:**
  - Automatically calculates daily units from cumulative meter readings (`Today's Reading - Previous Reading`).
  - Supports progressive slab calculations for both **≤ 500 units** (first 200 units free) and **> 500 units** (first 100 units free).
  - Displays both **Estimated Current Bill** and **Projected 60-Day Cycle Cost**.
- **Appliance Usage Breakdown:** Interactive donut chart covering **AC**, **Fridge**, **Water Heater**, **Lights & Fans**, and **Others** (TV, washing machine, iron box, mixie, chargers, etc.).
- **Bilingual Support (EN | தமிழ்):** One-click language toggle translating navigation, KPI cards, forms, alerts, and eco-saving tips between English and Tamil.
- **Smart Alerts & Gamification:**
  - Notification bell dropdown for anomaly spikes, daily limit warnings, and free-slab threshold alerts.
  - Dynamic achievement badges (**Eco Champion**, **Smart Saver**, **Energy Watch**) based on 60-day consumption.
- **Data Management:** Manual daily meter entry, CSV bulk upload, and sample/cycle CSV export tools.
- **Eco-Friendly UI/UX:** Sustainable Energy theme featuring Forest Green, Pure White, and Soft Light Cream palettes with organic wave and botanical leaf line-art accents, custom hexagonal logo, animated splash screen, and responsive Bento-grid layout.

---

## Screenshots

| Splash Screen | Login / Register | Dashboard |
| :---: | :---: | :---: |
| ![Splash Screen](screenshots/splash.png.png) | ![Login Page](screenshots/login.png.png) | ![Dashboard](screenshots/dashboard.png.png) |


---

## TNEB Domestic LT-IA Tariff Logic (60-Day Cycle)

### Consumption ≤ 500 Units (First 200 Units Free)
| Unit Slab (60 Days) | Rate per Unit (₹) |
| :--- | :--- |
| 1 – 200 units | ₹0 (Free) |
| 201 – 400 units | ₹4.70 |
| 401 – 500 units | ₹6.30 |

### Consumption > 500 Units (First 100 Units Free)
| Unit Slab (60 Days) | Rate per Unit (₹) |
| :--- | :--- |
| 1 – 100 units | ₹0 (Free) |
| 101 – 400 units | ₹4.70 |
| 401 – 500 units | ₹6.30 |
| 501 – 600 units | ₹8.40 |
| 601 – 800 units | ₹9.45 |
| 801 – 1000 units | ₹10.50 |
| Above 1000 units | ₹11.55 |

---

## Tech Stack

- **Frontend:** React.js, Vite, Tailwind CSS, Recharts
- **State & Storage:** Browser `localStorage` (per-user session and data persistence)
- **Deployment:** Vercel

---

## Future Enhancements (Planned Backend & ML)

- **Backend API:** Python (**FastAPI**) for secure server-side authentication and data management.
- **Database:** **MySQL** for scalable cloud storage of user profiles and historical meter readings.
- **Machine Learning:** **Scikit-learn** integration for end-of-cycle consumption forecasting (**Random Forest**) and real-time spike/anomaly detection (**Isolation Forest**).

---

## Getting Started (Local Setup)

### Prerequisites
- Node.js (v18 or higher)
- npm

### Installation & Running Locally

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/kavi-raj25/intelli-watt-app-deployment.git](https://github.com/kavi-raj25/intelli-watt-app-deployment.git)
   cd intelli-watt-app-deployment
