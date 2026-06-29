# SystemCanvas

> **Drag. Connect. Simulate. Understand.**
> A visual distributed systems playground for developers who want to *see* backend concepts — not just read about them.

---

## What is SystemCanvas?

SystemCanvas is an interactive browser-based tool that lets you design backend architectures visually, then run live simulations to observe how they behave under real-world conditions — latency spikes, cache failures, database crashes, traffic surges.

Think of it as **Figma meets AWS Architecture Diagrams meets a network simulator** — but built specifically to make you a better engineer.

---

## Why It Exists

Most developers understand distributed systems *theoretically*. They can explain what Redis does, or why Kafka exists. But they've never *watched* what happens to average latency when cache hit ratio drops from 95% to 30%.

SystemCanvas makes that visible. Interactive. Memorable.

---

## Demo Scenarios

### Scenario 1 — Remove Redis from the stack

```
Before:
  Browser → API Gateway → Load Balancer → Service → Redis → MongoDB
  Average latency: 12ms

After removing Redis:
  Browser → API Gateway → Load Balancer → Service → MongoDB
  Average latency: 230ms   (+1817%)
```

### Scenario 2 — Database failure cascade

```
MongoDB → 🔴 Failure
↓
503 Errors spike
↓
Retry storm begins
↓
Circuit Breaker activates
↓
Graceful degradation
```

### Scenario 3 — Load balancer in action

```
Service A → 🔴 Crash
↓
Load Balancer detects unhealthy node
↓
All traffic → Service B
↓
Zero downtime
```

---

## Features

### Visual Canvas
- Drag-and-drop 35+ components across 8 categories
- Connect components with typed edges (HTTP, TCP, gRPC, events)
- Label connections with protocols and expected throughput
- Auto-layout and manual positioning

### Live Simulation Engine
- Green animated dots represent in-flight requests
- Every node computes: processing time, queue depth, failure probability, retries
- Results stream in real time via WebSocket

### Simulation Controls
| Control | Range | Effect |
|---|---|---|
| Traffic | 100 → 10,000 req/s | Watch architecture collapse under load |
| Redis latency | 2ms → 50ms | See cache degradation |
| DB failure rate | 0% → 80% | Trigger circuit breakers |
| Cache hit ratio | 95% → 10% | Measure cold-cache cost |
| CPU pressure | 20% → 98% | Induce queue buildup |

### Dashboard Metrics
- Requests/sec, Failures/sec, Success %
- Average and P99 latency
- Cache hit rate, queue length, retry count
- Live throughput graph

### AI Assistant
Ask natural language questions mid-simulation:
- *"Why is my system slow?"*
- *"What would happen if I added a second Redis instance?"*
- *"Explain why circuit breakers matter here"*

### Learning Mode
Click any component to reveal:
- What it is, and why it exists
- When to use it (and when not to)
- Real companies that rely on it
- Common interview questions about it

### Save & Share
- Save architectures as named projects (Netflix Clone, Instagram Backend, Uber Surge)
- Public share links
- Import/export as JSON
- Fork community templates

---

## Component Library

| Category | Components |
|---|---|
| Networking | Client, Browser, Mobile App, DNS, CDN, API Gateway, Reverse Proxy, Load Balancer |
| Backend | REST API, GraphQL, Auth Service, Payment Service, Notification Service, AI Service |
| Databases | MongoDB, PostgreSQL, MySQL, Cassandra |
| Cache | Redis, Memcached |
| Messaging | Kafka, RabbitMQ, SQS |
| Storage | S3, Cloudinary |
| Monitoring | Prometheus, Grafana, ELK Stack |
| Security | Firewall, WAF, OAuth, JWT |

---

## Tech Stack

### Frontend
```
React 18 + TypeScript
React Flow          — drag-and-drop canvas
Zustand             — global state
Framer Motion       — request animations
Recharts            — live metrics dashboard
Tailwind CSS        — styling
```

### Backend
```
Node.js + Express
Socket.IO           — real-time simulation streaming
MongoDB             — save projects, user data
Redis (Upstash)     — session caching
BullMQ              — long-running simulation jobs
OpenAI / Gemini     — AI assistant
```

### Deployment (100% free tier)
```
Frontend    → Vercel
Backend     → Render
Database    → MongoDB Atlas (512MB free)
Redis       → Upstash (10K requests/day free)
Auth        → Clerk or Auth.js
CI/CD       → GitHub Actions
```

---

## Implementation Roadmap

### Phase 1 — MVP (Week 1–2)
- [ ] Canvas with drag-and-drop nodes
- [ ] Connect nodes with edges
- [ ] Hardcoded request animation (green dots moving through graph)
- [ ] Basic latency simulation per node type
- [ ] Static metrics panel

### Phase 2 — Simulation Engine (Week 3–4)
- [ ] Configurable node properties (latency, failure rate)
- [ ] Real simulation math (queue theory, Little's Law)
- [ ] WebSocket streaming from backend
- [ ] Live metrics dashboard
- [ ] Failure cascade logic (circuit breakers, retries)

### Phase 3 — AI + Learning (Week 5–6)
- [ ] Learning mode per component
- [ ] AI assistant (OpenAI/Gemini integration)
- [ ] Optimization suggestions from AI
- [ ] Interview Q&A mode

### Phase 4 — Collaboration (Week 7–8)
- [ ] User accounts + auth
- [ ] Save and load projects
- [ ] Public share links
- [ ] Community architecture templates
- [ ] Fork/remix projects

---

## Local Development

```bash
# Clone
git clone https://github.com/yourusername/system-canvas.git
cd system-canvas

# Frontend
cd client
npm install
npm run dev

# Backend
cd ../server
npm install
cp .env.example .env    # Add MONGODB_URI, REDIS_URL, OPENAI_KEY
npm run dev
```

Frontend runs at `http://localhost:5173`
Backend runs at `http://localhost:4000`

---

## Environment Variables

```env
# server/.env
MONGODB_URI=mongodb+srv://...
REDIS_URL=rediss://...
OPENAI_API_KEY=sk-...
PORT=4000
CLIENT_URL=http://localhost:5173
```

---

## Architecture (Meta — SystemCanvas itself)

```
React Canvas (React Flow)
        │
    Zustand Store
        │
  Simulation Runner (client-side for MVP)
        │
    Socket.IO  ←──────────── Node.js Simulation Engine
        │                            │
   Live UI Update              BullMQ Jobs
                                     │
                              MongoDB + Redis
```

---

## Interview Talking Points This Project Gives You

| Concept | How SystemCanvas demonstrates it |
|---|---|
| Caching | Remove Redis, watch latency explode |
| Circuit Breakers | Break DB, watch circuit open at failure threshold |
| Load Balancing | Kill one service, watch traffic reroute |
| Message Queues | Add Kafka, smooth out traffic spikes visually |
| CAP Theorem | Split the network, see consistency vs availability tradeoffs |
| Rate Limiting | Crank traffic to 10K req/s, watch API Gateway throttle |
| Horizontal Scaling | Add more service nodes, watch latency drop |

---


