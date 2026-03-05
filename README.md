# Datacentre Monitoring Lab (Prometheus + Grafana + Node Exporter)

**Problem:**  **messy, scattered, and difficult to understand** server merics; makes it easy to miss early warning signs.  
**Solution:** Centralised monitoring stack; Prometheus collects Linux host metrics and Grafana turns it into clear,visual and actionable dashboards.  
**Summary:** Docker Compose, Prometheus (metrics scraping/storage), Node Exporter (CPU/RAM/disk/network metrics), Grafana (visualisation).  
**Run:** `docker compose up -d` → Prometheus: `http://localhost:9090` | Grafana: `http://localhost:3000` (login `admin/admin`).

