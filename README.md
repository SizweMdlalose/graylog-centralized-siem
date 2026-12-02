# Centralised SIEM Deployment Using Graylog

![SIEM](https://img.shields.io/badge/Security-SIEM-blue)
![Graylog](https://img.shields.io/badge/Graylog-7.1-orange)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED)
![MongoDB](https://img.shields.io/badge/MongoDB-7.0-47A248)
![Status](https://img.shields.io/badge/Deployment-Operational-success)

## Project Overview

This project documents the deployment, configuration and operation of a centralised Security Information and Event Management (SIEM) environment using Graylog.

The objective was to establish a central logging and security monitoring platform capable of collecting, processing, analysing and visualising events from Windows endpoints and network infrastructure.

The SIEM environment was deployed on Ubuntu Server 24.04 using Docker, with Graylog 7.1, Graylog Data Node 7.1 and MongoDB 7.0.

The completed implementation integrates Windows endpoint monitoring through Graylog Sidecar and Winlogbeat, alongside network event collection from Ubiquiti UniFi gateway infrastructure.

The project demonstrates practical experience in:

- SIEM deployment and administration.
- Linux server administration.
- Docker-based infrastructure.
- Centralised log management.
- Windows endpoint monitoring.
- Windows event log collection.
- Network security monitoring.
- UniFi gateway integration.
- Log ingestion and processing.
- Security dashboards and event analysis.
- Infrastructure troubleshooting.

---

## Project Objectives

The primary objectives were to:

1. Deploy a centralised Graylog SIEM environment.
2. Establish a reliable log collection infrastructure.
3. Integrate Windows endpoints using Sidecar and Winlogbeat.
4. Collect network-related events from UniFi infrastructure.
5. Configure Graylog inputs and log processing.
6. Develop dashboards for security event visibility.
7. Establish a foundation for future security monitoring and detection engineering.

---

## Technology Stack

| Component | Technology | Version |
|---|---|---|
| Operating System | Ubuntu Server | 24.04 |
| SIEM Platform | Graylog | 7.1 |
| Log Storage Backend | Graylog Data Node | 7.1 |
| Database | MongoDB | 7.0 |
| Container Platform | Docker | Docker-based deployment |
| Endpoint Collection | Graylog Sidecar | Configured |
| Log Shipper | Winlogbeat | Configured |
| Network Infrastructure | Ubiquiti UniFi | Gateway |
| Virtualisation | Oracle VirtualBox | Lab environment |

---

## Infrastructure Specifications

The central SIEM was deployed using an Ubuntu virtual machine hosted on Oracle VirtualBox.

| Specification | Configuration |
|---|---|
| Virtualisation | Oracle VirtualBox |
| Operating System | Ubuntu Server 24.04 |
| Allocated Memory | 8 GB RAM |
| Virtual Storage | 100 GB |
| Network Mode | NAT |
| Graylog Web Interface | Port 9000 |
| Windows Beats Input | Port 5044 |
| UniFi Syslog Input | UDP 5140 |

The listed ports reflect the configured lab environment and should be checked against the actual deployment configuration before reproduction.

---

## Architecture Overview

The environment consists of a central Graylog server collecting events from Windows endpoints and UniFi network infrastructure.

### Logical Architecture

```mermaid
flowchart TB
    subgraph ENDPOINTS["Windows Endpoint Infrastructure"]
        W["Windows Workstations / Servers"]
        S["Graylog Sidecar"]
        B["Winlogbeat"]
        W --> S --> B
    end

    subgraph NETWORK["Network Infrastructure"]
        U["UniFi Gateway"]
        L["Syslog Events"]
        U --> L
    end

    subgraph SIEM["Centralised SIEM Infrastructure"]
        G["Graylog 7.1"]
        D["Graylog Data Node 7.1"]
        M["MongoDB 7.0"]
        DB["Security Dashboards"]
        G --> D
        G --> M
        G --> DB
    end

    B -->|"Beats Input"| G
    L -->|"Syslog Input"| G
```

---

## Implementation

### 1. Ubuntu Infrastructure Deployment

An Ubuntu Server 24.04 virtual machine was provisioned using Oracle VirtualBox.

The initial configuration included:

- 8 GB RAM.
- 100 GB virtual disk.
- NAT networking.

The Ubuntu environment hosts the centralised SIEM infrastructure.

### 2. Docker Deployment

Docker was configured to host the Graylog application stack.

The deployment includes persistent services and automatic container restart configuration.

The configured restart policy was:

`unless-stopped`

### 3. Graylog Installation

Graylog 7.1 was deployed alongside its supporting infrastructure.

The application stack consists of:

- Graylog Server 7.1.
- Graylog Data Node 7.1.
- MongoDB 7.0.

The Graylog web interface was configured for administration, event searching and monitoring.

### 4. Windows Endpoint Integration

Windows endpoint monitoring was implemented using Graylog Sidecar and Winlogbeat.

The integration enables centralised collection of Windows event logs.

Configured event categories include:

- Security.
- System.
- Application.

This provides visibility into endpoint activity and security-relevant Windows events.

### 5. UniFi Network Integration

The UniFi gateway was integrated with Graylog through syslog forwarding.

The integration provides central visibility into gateway and network-related events.

Monitoring areas include:

- Firewall-related activity.
- Network security events.
- Gateway events.
- VPN-related activity.
- Administrative events.

### 6. Dashboards and Monitoring

Graylog searches and dashboards were configured to provide visibility into collected log data.

The dashboards support centralised event monitoring and investigation.

---

## Implementation Status

| Component | Status |
|---|---|
| Ubuntu Server 24.04 | Operational |
| Docker deployment | Operational |
| Graylog 7.1 | Operational |
| Graylog Data Node 7.1 | Operational |
| MongoDB 7.0 | Operational |
| Windows Sidecar | Operational |
| Winlogbeat | Operational |
| Windows event collection | Operational |
| UniFi syslog integration | Operational |
| Graylog dashboards | Configured |

**Project status: Initial single-site SIEM implementation completed and operational.**

---

## Technical Challenges and Troubleshooting

The implementation involved practical infrastructure configuration and troubleshooting across multiple technologies.

Key engineering areas included:

- Docker container deployment and service management.
- Graylog service health and availability.
- Remote access to the central SIEM.
- Windows Sidecar and Winlogbeat configuration.
- Windows event ingestion.
- Syslog transport and ingestion.
- Network input configuration.
- Timezone configuration.
- Log source identification.
- Dashboard configuration.

Detailed investigation notes and resolutions are documented in the troubleshooting directory.

---

## Security Considerations

The deployment follows security-conscious infrastructure practices.

Areas of consideration include:

- Restricting access to Graylog administration.
- Securing log transportation.
- Protecting application credentials.
- Applying network restrictions.
- Maintaining appropriate access permissions.
- Protecting sensitive log information.
- Establishing backup and recovery procedures.

No production credentials, private keys, access tokens or client-sensitive information should be published.

---

## Future Enhancements

Potential future improvements include:

- Custom security detection rules.
- Advanced event correlation.
- Automated alert notifications.
- Additional Windows endpoint integrations.
- Microsoft 365 security event integration.
- Endpoint security platform integration.
- Enhanced network traffic monitoring.
- Improved security reporting.
- Expansion to additional sites.

These enhancements are outside the scope of the completed initial implementation.

---

## Project Outcome

The project successfully established a working centralised SIEM environment using Graylog.

It demonstrates hands-on implementation across Linux infrastructure, containerisation, Windows event monitoring, network security logging and SIEM administration.

The environment provides a foundation for further development in security monitoring, threat detection and incident investigation.

**Technologies:** Graylog | Ubuntu | Docker | MongoDB | Windows Server | Winlogbeat | UniFi | SIEM | Security Monitoring

---

## Author

Cybersecurity | Cloud Security | Infrastructure Engineering

This project forms part of my practical cybersecurity and security engineering portfolio, demonstrating real-world infrastructure deployment, centralised security monitoring and SIEM administration.
