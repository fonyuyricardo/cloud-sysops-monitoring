# Project 2: Cloud SysOps Monitoring & Alerting System

## 📌 Overview

This project builds a Cloud SysOps Monitoring & Alerting System using:

- Docker Desktop
- PowerShell
- Prometheus
- Grafana
- Node Exporter
- Alertmanager

The system monitors server metrics (CPU, memory, disk) and triggers alerts when thresholds are exceeded.

---

## 🏗 Architecture

User Machine (Windows + Docker Desktop)

    ├── Prometheus (Metric Collection & Storage)
    ├── Node Exporter (System Metrics)
    ├── Grafana (Visualization Dashboard)
    └── Alertmanager (Alert Handling)

All components run as Docker containers using Docker Compose.

---

## 🛠 Technologies Used

- Docker Desktop
- Docker Compose
- PowerShell
- Prometheus
- Grafana
- Node Exporter
- Alertmanager

---

## 📂 Project Structure

monitoring-project/
│
├── docker-compose.yml
├── prometheus.yml
├── alert.rules.yml
└── README.md

🌐 Access Services

Service	              URL

Prometheus	http://localhost:9090

Grafana	http://localhost:3000

Alertmanager	http://localhost:9093

Node Exporter	http://localhost:9100


📈 Future Improvements

- Email notifications

- Slack alerts

- Deploy on AWS EC2

- Add Loki for log monitoring

- Secure with HTTPS and authentication

- Store persistent volumes