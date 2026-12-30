
# **Reference Stack**

This Enterprise Open Source stack is designed for a self-hosted private data center and is built on open-source software. It is centered on Debian GNU/Linux, and most of its platform components are Debian-based. The exception being OPNsense, which is based on FreeBSD.
  
## **1. Infrastructure & Virtualization**

| Platform                   | Responsibility                         | Access URL               |
| -------------------------- | -------------------------------------- |--------------------------|
| Proxmox VE                 | Virtualization and VM Management       |
| Proxmox Datacenter Manager | Centralized Infrastructure Management  |pdm.company.local|
| Proxmox Backup Server      | Backup, Recovery and Disaster Recovery |pbs.company.local|
| TrueNAS | Network Attached Storage (NAS) and Storage Management |nas.company.local|

## **2. Security & Monitoring**

| Platform | Responsibility                         | Access URL               |
| -------- | -------------------------------------- |--------------------------|
| OPNsense | Firewall, Routing and Network Security, Certificate Authority |fw.company.local|
| Zabbix   | Infrastructure Monitoring and Alerting |mon.company.local |
| Wazuh    | Security Monitoring, SIEM and XDR      |sec.company.local |
| Graylog	 |Centralized Log Management, Log Analysis and Alerting |logs.company.local|

## **3. Operational & Automation**

| Platform | Responsibility                                  | Access URL               |
| -------- | ----------------------------------------------- |--------------------------|
| Gitea    | Git Repository and Source Code Management       | git.company.local |
| OpenTofu | Infrastructure as Code (IaC)                    |
| OpenBao  | Secrets Management, PKI and Machine Credentials |
| Ansible  | Configuration Management and IT Automation      |

## **4. Business & Corporate Services**

| Platform  | Responsibility                                               | Access URL               |
| --------- | ------------------------------------------------------------ |--------------------------|
| Samba AD + Keycloak + SSSD  | Identity Management, Domain Services, LDAP, Kerberos and SSO | id.company.local|
| BookStack | Knowledge Base and Technical Documentation                   |docs.company.local        |
| GLPI      | IT Service Management (ITSM) and IT Asset Management         |sdesk.company.local       |
| Bitwarden | Password and Team Credentials Management                     |pass.company.local        |
| Nextcloud | File Sharing, Collaboration and Document Management          |colab.company.local       |
| Odoo      | Enterprise Resource Planning and Business Process Management |portal.company.local      |
| FreePBX	  | IP PBX, VoIP Telephony and Unified Communications            |pbx.company.local         |
