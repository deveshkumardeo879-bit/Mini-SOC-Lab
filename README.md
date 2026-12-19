# Mini SOC Lab Using Wazuh

A hands-on Security Operations Center (SOC) lab built using Wazuh to monitor a Windows endpoint, collect security events, and investigate file-integrity changes.

## Project Overview

This project demonstrates the deployment of a basic SIEM environment using Wazuh and Docker, integrated with a Windows 11 endpoint.

## Technologies Used

- Wazuh 5.0.0
- Docker Desktop
- Docker Compose
- Windows 11
- Wazuh Windows Agent

## Lab Architecture

The lab includes:

1. Wazuh Manager – Processes endpoint security events.
2. Wazuh Indexer – Stores and indexes security data.
3. Wazuh Dashboard – Provides a centralized monitoring interface.
4. Windows Endpoint – Sends security events through the Wazuh Agent.

## Implemented Features

### Windows Endpoint Monitoring
- Connected Windows 11 endpoint.
- Verified active agent status.
- Collected Windows Security, System and Application events.

### Security Event Investigation
Investigated Windows events:

- Event ID 4798 – Local group membership enumeration.
- Event ID 4625 – Failed logon.
- Event ID 4624 – Successful logon.

### File Integrity Monitoring
- Verified monitored Windows directories.
- Tested real-time file creation detection.
- Confirmed successful FIM event generation.
- Removed the test file after verification.

### SIEM Investigation
- Used Wazuh Discover.
- Searched Windows security events.
- Examined event fields and process information.
- Practised basic SOC alert triage.

## Skills Practised

- SIEM deployment
- Windows endpoint monitoring
- Security event analysis
- File Integrity Monitoring
- Real-time file-change detection
- Basic SOC investigation
- Incident documentation

## Project Evidence

Screenshots and the project report are included in this repository.

## Project Status

Core lab deployment and real-time FIM verification completed.

## Disclaimer

Educational project created for learning defensive cybersecurity monitoring and SOC investigation.
