📦 What's Inside
Backend (/backend) — Node.js + Express

REST API with 11 endpoints (sensors, alerts, analytics, ML, health)
Real-time WebSocket broadcasting sensor data every 5 seconds
ML Engine with 4 statistical models (contamination, anomaly, scarcity, WQI forecast)
Sensor simulator for 8 Indian cities (Bhopal, Delhi, Hyderabad, etc.)
Winston logging, rate limiting, helmet security

Frontend (/frontend) — React + Vite + Tailwind

Dark navy dashboard with live WQI charts (Recharts)
5 pages: Dashboard, Sensors, Alerts, AI Engine, Analytics
WebSocket auto-reconnect hook for live updates
Radar chart ML risk visualization, quality distribution pie

DevOps

docker-compose.yml — spin up everything in one command
Dockerfile.backend + Dockerfile.frontend — production multi-stage builds
nginx.conf — reverse proxy with SSL + WebSocket support
.github/workflows/deploy.yml — full CI/CD to AWS ECS on push to main
