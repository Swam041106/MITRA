# 🚍 MITRA — Multimodal Integrated Transport

**Smarter routes. Connected journeys. Sustainable mobility.**

![React Native](https://img.shields.io/badge/React%20Native-Mobile%20App-61DAFB?logo=react&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-In--Memory%20Store-DC382D?logo=redis&logoColor=white)
![HackX 2.0](https://img.shields.io/badge/HackX%202.0-Hackathon-7C3AED)

MITRA is an AI-driven smart mobility platform developed and presented at **HackX 2.0** to transform transportation in Tier 2 and Tier 3 Indian cities.

The platform integrates auto-rickshaws, buses, and e-rickshaws into a unified transportation ecosystem, combining intelligent multimodal route optimization, real-time GPS tracking, integrated booking, safety features, offline-first functionality, and sustainability analytics.

## 🎯 Problem Statement

Public transportation in Tier 2 and Tier 3 Indian cities is frequently fragmented across different modes. Commuters face challenges such as:

- Limited coordination between buses, auto-rickshaws, and e-rickshaws.
- Uncertainty about vehicle availability and location.
- Inefficient first-mile and last-mile connectivity.
- Difficulty comparing routes on travel time, cost, and environmental impact.
- Unreliable mobile internet connectivity.
- Limited access to integrated booking and safety features.

MITRA addresses these challenges through a single intelligent platform that enables commuters to plan, book, and monitor multimodal journeys.

## 🚀 Key Features

### Intelligent Multimodal Routing

- AI-powered route optimization using a **Modified Dijkstra Algorithm**.
- Three route recommendation modes: **Fastest, Cheapest, and Greenest**.
- Optimized mode-switching between auto-rickshaws, buses, and e-rickshaws.
- Integrated trip planning for first-mile, main journey, and last-mile mobility.

### Real-Time Tracking and Connectivity

- Real-time GPS tracking and live vehicle location updates.
- WebSocket-based bidirectional communication.
- Live vehicle tracking and route monitoring.
- Automatic REST API fallback when WebSocket connectivity is interrupted.
- Offline-first architecture using AsyncStorage for supported locally accessible functionality.

### Unified Booking and Trip Management

- Multimodal booking within a unified application.
- Centralized trip management across supported transport modes.
- Integrated route monitoring during a journey.

### Driver Dashboard

- Dedicated driver dashboard.
- Trip management and trip-level analytics.
- Earnings analytics to support driver visibility and operational insights.

### Safety and Verification

- JWT-based authentication using python-jose.
- Driver verification features.
- SOS safety features for commuters.

### Sustainable Mobility

- Greenest route recommendations.
- Per-ride carbon footprint tracking.
- Sustainability insights that help users compare travel alternatives.
- A project-reported potential reduction of up to 90% in CO₂ emissions compared with private vehicles in modeled scenarios. Actual reductions depend on travel distance, transport mix, occupancy, emission factors, and the private-vehicle baseline; this figure has not been independently validated.

## 🧠 Technology Stack

| Component | Technology | Purpose |
| --- | --- | --- |
| Mobile Frontend | React Native | Cross-platform mobile application |
| Backend | FastAPI (Python) | API services and application logic |
| Database | PostgreSQL | Persistent, structured application data |
| In-Memory Data Store | Redis | Efficient access to transient or cached data |
| Real-Time Communication | WebSockets | Live GPS tracking and bidirectional updates |
| API Communication | REST APIs | Application requests and fallback communication |
| Maps and Geolocation | Google Maps API | Map visualization and geographic information |
| Offline Storage | AsyncStorage | Local data persistence for offline-first functionality |
| Authentication | JWT (python-jose) | Token-based authentication |
| Route Optimization | Modified Dijkstra Algorithm | Intelligent multimodal route recommendations |

## 🏗️ High-Level System Architecture

The following diagram illustrates the conceptual relationships between the application's documented features and technologies.

```mermaid
flowchart TD
    A[Commuter App - React Native] --> B[FastAPI Backend]
    D[Driver Dashboard] --> B
    A --> M[Google Maps API]
    A --> O[AsyncStorage - Offline Access]
    B --> R[Modified Dijkstra Route Optimization]
    R --> F[Fastest Route]
    R --> C[Cheapest Route]
    R --> G[Greenest Route]
    B --> P[PostgreSQL]
    B --> Q[Redis]
    B --> J[JWT Authentication and Verification]
    B --> T[Booking and Trip Management]
    B --> S[Sustainability Insights]
    V[GPS Location Updates] --> W[WebSocket Communication]
    W --> A
    W --> D
    B -. REST API Fallback .-> A
```

## 🧮 Route Optimization — Modified Dijkstra Algorithm

MITRA applies a modified version of Dijkstra's shortest-path algorithm to support route selection across multiple transport modes.

Conceptually, a transportation network can be represented as a weighted graph where locations and transfer points are nodes and available transport connections form edges. Different route objectives guide the selection of a suitable journey.

| Route Mode | Objective |
| --- | --- |
| Fastest | Prioritize shorter travel time. |
| Cheapest | Prioritize lower journey cost. |
| Greenest | Prioritize lower estimated carbon emissions. |

The route optimization functionality also supports switching between available transport modes, making multimodal journeys possible within the same application.

## 🔄 Application Workflow

1. A commuter accesses MITRA and specifies a journey.
2. The routing engine evaluates multimodal transportation options.
3. The platform presents Fastest, Cheapest, and Greenest route recommendations.
4. The commuter selects and books a suitable trip.
5. Live GPS and WebSocket-based updates support journey monitoring.
6. REST API fallback provides an alternative communication method during WebSocket interruptions, while offline-first functionality supports access to available local data.
7. Per-ride sustainability insights provide information about the journey's estimated carbon footprint.

## 💡 What Makes MITRA Different?

| Conventional Mobility Challenges | MITRA's Approach |
| --- | --- |
| Separate transport services | Unified multimodal transport ecosystem |
| Limited route comparison | Time-, cost-, and emission-oriented route recommendations |
| Uncertain vehicle location | Live GPS tracking and WebSocket updates |
| Network interruptions | REST API fallback and offline-first architecture |
| Fragmented trip coordination | Integrated bookings and trip management |
| Limited sustainability information | Per-ride carbon footprint insights |
| Limited driver and passenger safety features | Driver verification and SOS features |

## 🌍 Real-World Applications

- Tier 2 and Tier 3 Indian city transportation networks.
- First-mile and last-mile connectivity.
- Regional and rural mobility.
- Smart city transportation systems.
- Sustainable public transport planning.
- Campus, township, and local commuter networks.

## 🛠️ Getting Started

### Prerequisites

- Node.js and a compatible React Native development toolchain
- Python and pip
- PostgreSQL
- Redis
- Google Maps API credentials
- Git

Clone the published repository:

```bash
git clone https://github.com/YOUR_USERNAME/MITRA.git
cd MITRA
```

Replace `YOUR_USERNAME` with your GitHub username. Follow the project's dependency manifests and configuration files to install and run the mobile application and FastAPI backend. Configure PostgreSQL, Redis, the Google Maps API credentials, and a strong JWT signing secret as required by the source code.

Do not commit API keys, authentication secrets, database passwords, or real user location data. Verify the repository-specific setup instructions against the actual source files before publishing.

## 🔮 Future Scope

- Expand support to additional transit modes and transportation operators.
- Integrate live traffic information and improved travel-time prediction.
- Extend offline maps and data synchronization.
- Improve accessibility-aware routing.
- Calibrate carbon emission estimates using verified transport data.
- Scale the platform to more regional and rural transportation networks.

## 🏆 Hackathon — HackX 2.0

MITRA was developed and presented at **HackX 2.0** as a collaborative smart mobility solution targeting accessibility, efficiency, and sustainability in Indian transportation networks.

The project combines full-stack mobile development, intelligent algorithms, real-time system architecture, authentication, mapping, database management, API integration, and collaborative problem-solving to address a practical mobility challenge.

## 👥 Team

- **Swayam Walawalkar**
- [Yash Vasandi](https://www.linkedin.com/in/yash-vasandi-0aa78a316/)
- [Saloni Gandhi](https://www.linkedin.com/in/saloni-gandhi-0626a4321/)
- [Stuti Doshi](https://www.linkedin.com/in/stutidoshi/)

## 🌱 Project Vision

MITRA aims to enable smarter travel decisions, improve transport accessibility, and encourage greener alternatives for commuters across India.

**Connecting transport. Empowering people. Building a greener future.**
