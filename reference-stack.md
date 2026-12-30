
# **Reference Stack**

This Enterprise Open Source stack is designed for a self-hosted private data center and is built on open-source software. It is centered on Debian GNU/Linux, and most of its platform components are Debian-based. The exception being OPNsense, which is based on FreeBSD.
  
## **1. Infrastructure & Virtualization**

| Platform                   | Responsibility                         |
| -------------------------- | -------------------------------------- |
| Proxmox VE                 | Virtualization and VM Management       |
| Proxmox Datacenter Manager | Centralized Infrastructure Management  |
| Proxmox Backup Server      | Backup, Recovery and Disaster Recovery |
| TrueNAS | Network Attached Storage (NAS) and Storage Management |

## **2. Security & Monitoring**

| Platform | Responsibility                         |
| -------- | -------------------------------------- |
| OPNsense | Firewall, Routing and Network Security |
| Zabbix   | Infrastructure Monitoring and Alerting |
| Wazuh    | Security Monitoring, SIEM and XDR      |
| Graylog	 |Centralized Log Management, Log Analysis and Alerting |

## **3. Operational & Automation**

| Platform | Responsibility                                  |
| -------- | ----------------------------------------------- |
| Gitea    | Git Repository and Source Code Management       |
| OpenTofu | Infrastructure as Code (IaC)                    |
| OpenBao  | Secrets Management, PKI and Machine Credentials |
| Ansible  | Configuration Management and IT Automation      |

## **4. Business & Corporate Services**

| Platform  | Responsibility                                               |
| --------- | ------------------------------------------------------------ |
| BookStack | Knowledge Base and Technical Documentation                   |
| GLPI      | IT Service Management (ITSM) and IT Asset Management         |
| Bitwarden | Password and Team Credentials Management                     |
| Nextcloud | File Sharing, Collaboration and Document Management          |
| Odoo      | Enterprise Resource Planning and Business Process Management |
| FreePBX	  | IP PBX, VoIP Telephony and Unified Communications            |
