# Linux Infrastructure Automation, SNMPv3 & Observability Stack

<div align="center">

![Ansible](https://img.shields.io/badge/Automation-Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Docker](https://img.shields.io/badge/Containers-Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Grafana](https://img.shields.io/badge/Dashboards-Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![InfluxDB](https://img.shields.io/badge/TSDB-InfluxDB-22ADF6?style=for-the-badge&logo=influxdb&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/Telemetry-OpenTelemetry-000000?style=for-the-badge&logo=opentelemetry&logoColor=white)

</div>

Automated Linux infrastructure provisioning, centralized logging, SNMPv3 monitoring, and modern observability stack built with **Ansible**, **Docker**, **InfluxDB**, **Telegraf**, **OpenTelemetry**, and **Grafana**.

Developed as part of the **Network Management & Administration (GAR)** curriculum at **Escuela Politécnica Superior (Universidad de Alcalá)**.

---

## 🎯 Key Engineering Capabilities

* **Infrastructure as Code with Ansible:** Idempotent playbooks deploying Nginx + PHP-FPM via Jinja2 templates, SNMPv3 daemons (`snmpd`), and complete observability agents across containerized Linux hosts.
* **Centralized Syslog & Rotation:** Severity-based `rsyslog` routing, remote UDP/514 forwarding, and automated `logrotate` policies.
* **Multi-Protocol Telemetry & Metrics:** System metrics collection with **Telegraf**, agentless network polling via **SNMPv2/SNMPv3**, and unified telemetry pipelines via **OpenTelemetry Collector**.
* **Provisioned Observability & Alerting:** Code-defined Grafana datasources (`InfluxDB`), JSON dashboards, and automated threshold alerting rules.

---

## 📁 Repository Structure

```text
linux-observability-ansible-stack/
├── 01-syslog-and-logrotate/
│   ├── host1/                       # rsyslog custom rules (local0, *.crit, UDP/514 forwarding) & logrotate
│   ├── host2/                       # Remote syslog collector configuration
│   └── host3/                       # Secondary host syslog rules
├── 02-ansible-nginx-snmpv3/
│   ├── snmpv3.yml                   # Ansible playbook configuring authenticated/encrypted SNMPv3
│   ├── snmpd.conf / snmp.conf       # Server & client SNMPv3 security configuration
│   └── p2/                          # Nginx + PHP-FPM Ansible deployment with Jinja2 templates
└── 03-observability-grafana-influx-otel/
    ├── docker-lab/                  # Multi-container Docker Compose lab & Dockerfiles (host/manager)
    ├── Practica1/                   # Single-host InfluxDB + Telegraf + Grafana provisioning & alerts
    ├── Practica2/                   # Multi-host monitoring adding remote SNMP agent polling
    └── Practica3/                   # OpenTelemetry Collector (`otel-config.yaml`) + Grafana OTEL dashboards
```

---

## 🔬 Architecture Modules

### 1. Centralized Logging (`01-syslog-and-logrotate`)
- Custom facility/program filtering (`local0` & `myAPP` $\rightarrow$ `/tmp/myAPP.log`), critical alert isolation (`*.crit`), and UDP port `514` forwarding.
- Automated `logrotate` policies preventing unbounded log growth.

### 2. Automated Service Provisioning (`02-ansible-nginx-snmpv3`)
- **`despliegue_web.yml`:** Installs Nginx and PHP-FPM, renders `nginx_site.conf.j2` & `index.php.j2` templates, validates configuration (`nginx -t`), and registers services under `supervisord`.
- **`snmpv3.yml`:** Automates `snmpd` installation and deploys hardened `snmpd.conf` / `snmp.conf` profiles.

### 3. TIG & OpenTelemetry Observability (`03-observability-grafana-influx-otel`)
- **Time-Series Storage & Collection:** `telegraf.conf` and `otel-config.yaml` scraping CPU, RAM, overlay filesystem, network I/O (`eth0`), and SNMP metrics at `10s` intervals into InfluxDB.
- **Grafana Provisioning as Code:** Zero-click provisioning for datasources (`influxdb.yml`, `otel-influxdb.yml`), alerting (`alerta.yml`), and multi-panel JSON dashboards (`host1.json`, `host2-snmp.json`, `host2-otel.json`).

---

## 👤 Author

**Jesús Gay Canelada**  
Telematics Engineering Student @ Universidad de Alcalá (UAH)  
- LinkedIn: [linkedin.com/in/jesus-gay](https://www.linkedin.com/in/jesus-gay)  
- GitHub: [@JesusGC03](https://github.com/JesusGC03)  
- Email: [jgaycanelada@gmail.com](mailto:jgaycanelada@gmail.com)
