# SOC Lab — Unified Security Operations Center

A self-hosted, open-source Security Operations Center (SOC) lab built on Ubuntu Server using Docker and Docker Compose.

This project combines endpoint monitoring, network intrusion detection, centralized security logging, incident management, threat intelligence enrichment, and digital forensics.

## Project Objectives

- Centralized security monitoring.
- Endpoint threat detection and investigation.
- Network intrusion detection.
- Security event collection and visualization.
- Incident and case management.
- IOC enrichment and analysis.
- Endpoint digital forensics and response.
- Future automated alert correlation.

## Technology Stack

| Component | Purpose |
|---|---|
| Wazuh Manager | Endpoint security monitoring and SIEM |
| Elasticsearch | Security event storage and search |
| Kibana | Log visualization and dashboards |
| Filebeat | Log collection and forwarding |
| Suricata | Network intrusion detection |
| TheHive | Incident and case management |
| Cortex | IOC analysis and enrichment |
| Velociraptor | Endpoint digital forensics and response |
| Docker | Container runtime |
| Docker Compose | Service orchestration |

## Architecture Overview

```text
                  Security Operations Center
                              |
                       Ubuntu Server
                              |
                       Docker Platform
                              |
       +----------------------+----------------------+
       |                      |                      |
   Wazuh Stack           Elastic Stack           Suricata
       |                      |                      |
 Endpoint Monitoring     Log Storage             Network IDS
       |                      |                      |
       +----------------------+----------------------+
                              |
                     Alert Integration Layer
                              |
                    TheHive Case Management
                              |
                         Cortex
                    IOC Enrichment
                              |
                       Velociraptor
                  Endpoint Investigation
```

## Deployment Environment

| Parameter | Target |
|---|---|
| Deployment | Single server |
| Workload | Lab / Testing |
| Operating System | Ubuntu Server 24.04 LTS |
| Container Platform | Docker Engine |
| Orchestration | Docker Compose |
| Network | Private lab network |
| Storage | Persistent Docker volumes |

## Repository Structure

```text
soc/
├── README.md
├── .gitignore
├── .env.example
├── LICENSE
├── config/
├── docker/
├── scripts/
├── integrations/
├── docs/
└── data/
```

## Deployment Roadmap

1. Prepare Ubuntu Server.
2. Install Docker Engine and Docker Compose.
3. Deploy Wazuh.
4. Deploy Elasticsearch, Kibana and Filebeat.
5. Configure Suricata.
6. Deploy TheHive.
7. Deploy Cortex.
8. Deploy Velociraptor.
9. Configure integrations and alert workflows.
10. Apply security hardening.
11. Configure backup and monitoring.

## Security Considerations

- Never commit passwords, API keys, or certificates.
- Do not expose internal databases or management APIs to the public internet.
- Restrict administrative interfaces to trusted networks.
- Use TLS for web interfaces.
- Use dedicated test endpoints for endpoint investigation.
- Back up persistent application data.
- Verify product compatibility before deployment.

## Important Notes

This project is intended for a controlled lab environment.

Running all components on one server requires sufficient CPU, RAM, and disk resources. Product integrations require additional configuration and are not automatically enabled by container deployment.

Product versions and configurations will be pinned and documented as the deployment files are developed.

## Project Status

**Status:** Initial repository development

**Deployment target:** Single-host Ubuntu SOC lab

## License

See the LICENSE file for licensing information.
