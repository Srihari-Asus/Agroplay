# 🌱 AgroPlay – Smart Farming, Made Easy

> An AI-powered smart agriculture platform designed to support farmers throughout the agricultural lifecycle through intelligent diagnosis, crop planning, market insights, agricultural learning, and digital assistance.

---

## 📌 About the Project

**AgroPlay** is an AI-assisted smart agriculture platform that brings essential agricultural tools and intelligent assistance into a unified ecosystem. It integrates AI-powered plant disease diagnosis, crop planning, agricultural activity verification, disease-risk awareness, market intelligence, post-harvest value addition, and gamified learning.

The platform aims to make agricultural information more accessible, support informed decision-making, and provide farmers with a smarter, more connected farming experience.

---

## 🚀 Key Features

- 🌿 **AI Plant Disease Diagnosis** – Analyze plant images and receive AI-assisted disease insights and recommendations.
- 🌾 **Smart Crop Planning** – Explore crop-related guidance to support cultivation decisions.
- 📍 **Disease Risk Awareness** – Understand potential agricultural disease risks through spatial awareness.
- 📊 **Market Intelligence** – Access market-related insights to support selling decisions.
- ✅ **Activity Verification** – Verify agricultural activities through evidence-based workflows.
- 🎮 **Gamified Learning** – Learn agricultural concepts through interactive challenges and activities.
- 🌱 **Post-Harvest Value Addition** – Explore opportunities to improve the value of agricultural produce.
- 🗣️ **AI Voice Assistant** – Interact through AI-assisted voice and multilingual capabilities.
- 🏪 **Agricultural Community & Marketplace** – Explore community engagement and agricultural market features.
- 🛡️ **Subsidy & Insurance Assistance** – Access agricultural support-related information.

---

## 🛠️ Tech Stack

### Frontend
- React 19
- TypeScript
- Tailwind CSS
- Vite
- i18next

### Backend
- Node.js
- Express.js
- REST APIs

### Database & Authentication
- SQLite / sql.js
- Firebase Authentication
- JWT
- bcrypt

### AI & Intelligent Services
- Google Gemini API
- AI-assisted image analysis
- Multimodal AI integration
- AI-powered voice interaction

### Development Tools
- Swagger / OpenAPI
- Git
- GitHub

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Farmer / User] --> B[AgroPlay Application]

    B --> C[Frontend Layer]
    C --> D[React + TypeScript]
    D --> E[Backend Layer]
    E --> F[Node.js + Express REST API]

    F --> G[AI Integration Layer]
    G --> H[Google Gemini AI]

    F --> I[Authentication Layer]
    I --> J[Firebase Authentication]
    I --> K[JWT / bcrypt]

    F --> L[Data Layer]
    L --> M[SQLite / sql.js]

    D --> N[Agricultural Modules]
    N --> O[Plant Diagnosis]
    N --> P[Crop Planning]
    N --> Q[Smart Monitoring]
    N --> R[Market Intelligence]
    N --> S[Learning & Community]
```

---

## 🌾 Farmer Interaction – Sequence Diagram

This sequence diagram illustrates how a farmer interacts with AgroPlay, from accessing the platform to receiving AI-assisted agricultural insights and completing learning activities.

```mermaid
sequenceDiagram
    actor Farmer
    participant App as AgroPlay App
    participant Backend as Backend Server
    participant AI as Gemini AI
    participant DB as Database

    Farmer->>App: Open AgroPlay
    App->>Backend: Authenticate / Request Dashboard
    Backend->>DB: Fetch Farmer Data
    DB-->>Backend: Return User Data
    Backend-->>App: Dashboard Information
    App-->>Farmer: Display Dashboard

    Farmer->>App: Upload Plant Image
    App->>Backend: Send Image for Diagnosis
    Backend->>AI: Analyze Image & Symptoms
    AI-->>Backend: Disease Insights & Recommendations
    Backend->>DB: Store Diagnosis
    Backend-->>App: Return Diagnosis Results
    App-->>Farmer: Display Disease Insights

    Farmer->>App: Request Crop Planning
    App->>Backend: Submit Crop Details
    Backend->>AI: Generate Crop Guidance
    AI-->>Backend: Crop Recommendations
    Backend-->>App: Return Crop Plan
    App-->>Farmer: Display Crop Plan

    Farmer->>App: Explore Market Insights
    App->>Backend: Request Market Information
    Backend->>DB: Retrieve Market Data
    DB-->>Backend: Return Market Data
    Backend-->>App: Market Insights
    App-->>Farmer: Display Market Information

    Farmer->>App: Complete Learning Activity
    App->>Backend: Submit Activity / Evidence
    Backend->>AI: Verify Evidence (if applicable)
    AI-->>Backend: Verification Result
    Backend->>DB: Update Progress
    Backend-->>App: Return Progress
    App-->>Farmer: Display Achievement
```

---

## 🔄 AgroPlay Workflow

```mermaid
flowchart LR
    A[Observe] --> B[Diagnose]
    B --> C[Plan]
    C --> D[Act]
    D --> E[Verify]
    E --> F[Learn]
    F --> G[Monitor]
    G --> H[Market]
    H --> I[Add Value]
```

AgroPlay follows an interconnected agricultural workflow that supports farmers from identifying crop-related issues to planning farming activities, learning, monitoring risks, exploring markets, and discovering value-addition opportunities.

---

## 📂 Core Modules

| Module | Description |
|---|---|
| Dashboard | Central overview of agricultural activities and insights |
| AI Lab | AI-powered agricultural assistance |
| Diagnosis | Plant health and disease analysis |
| Smart Monitor | Agricultural risk awareness and monitoring |
| Planner | Crop planning and agricultural guidance |
| Virtual Farm | Interactive agricultural experience |
| Learning | Educational content and guided learning |
| Games | Gamified agricultural learning |
| Activity Verification | Evidence-based agricultural activity validation |
| Market | Market intelligence and related insights |
| Marketplace | Agricultural community and market-related features |
| Insurance | Agricultural insurance information |
| Subsidies | Subsidy-related assistance |
| Seed Viability | Seed viability assessment |
| Voice Assistant | Voice-based AI interaction |

---

## 🎯 Project Objectives

- Integrate AI capabilities into practical agricultural workflows.
- Make agricultural knowledge more accessible through digital assistance.
- Support informed crop-health and cultivation decisions.
- Connect agricultural learning, monitoring, planning, and market awareness.
- Explore the potential of multimodal AI in agriculture.
- Develop a scalable foundation for future field testing and research.

---

## 🔬 Research Focus

AgroPlay explores the integration of AI-assisted agricultural technologies into a unified platform.

The research focuses on:

- AI-based plant disease diagnosis
- Context-aware agricultural assistance
- Evidence-based activity verification
- Spatial disease-risk awareness
- Agricultural market intelligence
- Gamified agricultural learning
- Multilingual and voice-based interaction
- Post-harvest value addition

The prototype serves as a foundation for further evaluation, field validation, usability studies, and improvements in agricultural AI reliability.

---

## 👨‍💻 My Role

### Full-Stack Developer & R&D Contributor

- Developed and integrated frontend components using React and TypeScript.
- Worked on backend functionality using Node.js and Express.
- Integrated AI-assisted functionalities using Google's Gemini APIs.
- Contributed to system architecture, module integration, and application workflows.
- Explored AI-driven solutions for agricultural diagnosis and decision support.
- Contributed to research planning and technical development of the prototype.

---

## 📈 Project Outcomes

- Developed a working smart agriculture research prototype.
- Integrated multiple AI-assisted agricultural functionalities into a unified platform.
- Established an interconnected workflow covering diagnosis, planning, learning, monitoring, and market awareness.
- Explored multimodal AI applications in agriculture.
- Created a foundation for future performance evaluation and real-world agricultural validation.

> AgroPlay is a research prototype. AI-generated agricultural recommendations are decision-support outputs and should not replace expert agricultural advice or field validation.

---

## 🔮 Future Scope

- Offline-first agricultural assistance.
- Lightweight on-device AI models for plant disease identification.
- Integration with IoT-based agricultural sensors.
- Field-data-based model validation.
- Expert-verified agricultural recommendations.
- Improved localized crop and weather intelligence.
- Farmer usability testing and real-world evaluation.

---

## ⚙️ Installation & Setup

### Prerequisites

- Node.js
- npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/AgroPlay.git
cd AgroPlay
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the project root.

```env
GEMINI_API_KEY=your_api_key
```

Add other environment variables required by the application.

### 4. Run the Development Server

```bash
npm run dev
```

> Depending on the project structure, the frontend and backend may require separate startup commands.

---

## 📸 Screenshots

<!-- Add screenshots of AgroPlay here -->

| Dashboard | AI Diagnosis |
|---|---|
| Add Dashboard Screenshot | Add Diagnosis Screenshot |

| Crop Planning | Market Insights |
|---|---|
| Add Crop Planning Screenshot | Add Market Screenshot |

---

## 🌍 Vision

Our vision is to create a connected, intelligent, and accessible agricultural ecosystem where technology empowers farmers with better information, practical learning, and data-assisted decision-making.

---

## 👥 Contributors

Developed as an AI-powered smart agriculture research and development project.

---

## 📄 License

License information will be added.

---

<div align="center">

### 🌱 AgroPlay – Bringing Intelligence, Learning & Innovation to Agriculture

</div>
