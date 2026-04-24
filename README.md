# FanFlow AI - APL Challenge

A Real-Time Agentic Stadium Experience explicitly designed for IPL fans to solve crowd movement, wait times, and coordination using the **Gemini 1.5 Flash API**. This is built as the submission for the **Google Cloud Agentic Premier League**.

## 🚀 Features

- **Glassmorphism Header**: Clean "Dark Mode" Cyberpunk theme with pulsing "LIVE" indicators.
- **Secure API Key Guard**: Ensures safe integration by requesting the user's Google AI Studio API Key before initiating the application state.
- **Simulated Live Telemetry Dashboard**: Self-updating metrics showcasing real-time fluctuation in total fans, food stall congestion, open gates, and wait time.
- **Interactive Zone Map Heatmap**: Real-time representation of different zones inside the stadium with matching system statuses seamlessly updated.
- **Agentic Chat Interface**: Real-time chat application connecting the user directly to a Gemini 1.5 Flash model equipped with System Thinking indicators and a unified persona.
- **Quick Action Grid**: A single-click prompt bar enabling users to instantly communicate critical queries efficiently to the AI without needing to type manually.

## 🛠 Prerequisites

- A Modern Web Browser
- A valid **Google AI Studio API Key** (or GCP Vertex AI configuration adjusted).
- Node.js & npm (for deploying via Firebase)

## ⚡ Deployment Instructions (Firebase)

Since this relies entirely on client-side JS + API interactions (single `index.html`), deployment via **Firebase Hosting** is extremely fast and scalable.

```bash
# 1. Install Firebase CLI globally
npm install -g firebase-tools

# 2. Login to your Google Cloud / Firebase Account
firebase login

# 3. Initialize Hosting in this local directory
firebase init hosting

# 4. Deploy your application
firebase deploy
```

Following the deployment step above, Firebase will provide you with a scalable URL (e.g., `yourapp.web.app`) to access the dashboard globally.

## 🧠 System Architecture details

To guarantee agentic context flow, the LLM is initialized with the following System Instruct payload within the JavaScript environment. By binding the latest dynamic data to what the user prompts, we guarantee minimal-latency responses specifically targeted to the fan problem:

> *You are FanFlow AI, an agent for a cricket stadium. Current stats: North Stand is LOW crowd (Gate A), South is HIGH (Avoid Gate D). Food stalls 7 & 9 are fastest. Be concise, use emojis, and give actionable directions.*

***

**#GoogleCloudAPL #Gemini #AgenticUI**
