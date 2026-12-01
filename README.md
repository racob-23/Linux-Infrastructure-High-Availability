# Linux Infrastructure and High Availability

## Project Overview

This project focused on the design, deployment, configuration, and validation of a Linux-based IT infrastructure simulating an enterprise environment.

The objective was to deploy and integrate essential network and system services while addressing key infrastructure requirements: secure communication, centralized access management, service availability, file sharing, and interoperability between Linux and Windows clients.

The project involved implementing five major infrastructure components, from DNS and secure file transfer to web load balancing and email services.

## Academic Context

- **Institution:** Université Alioune Diop de Bambey (UADB)
- **Faculty:** UFR SATIC
- **Department:** Information and Communication Technologies
- **Program:** Master 1 – Systems and Networks
- **Course:** Advanced Systems Administration (ASR)
- **Supervisor:** Mr. Sada Anne
- **Author:** Bocar NIASSE

## Infrastructure Components

### 1. DNS Infrastructure – BIND9

- Installation and configuration of a primary DNS server.
- Configuration of internal domain names and DNS records.
- Internal name resolution and connectivity validation.
- DNS queries tested using `nslookup`.

### 2. Secure File Transfer – FTPS

- Deployment and configuration of the `vsftpd` FTP server.
- Implementation of explicit FTP over TLS (FTPS).
- Configuration of virtual user authentication.
- Secure file transfer tests using `curl` and FileZilla.

### 3. Centralized File Sharing – Samba and DFS

- Implementation of centralized file-sharing services.
- Configuration of public and private shared directories.
- User authentication and access control.
- Client access and file-sharing tests from Linux and Windows systems.

### 4. Web Load Balancing and High Availability

- Deployment of HAProxy as a reverse proxy and load balancer.
- Configuration of two Apache web server instances.
- HTTPS configuration and SSL/TLS certificate deployment.
- Round-robin load balancing between backend servers.
- Web content synchronization using `rsync`.
- Validation of traffic distribution and backend availability.

### 5. Email Infrastructure – Postfix and Dovecot

- Configuration of Postfix for SMTP email services.
- Deployment of Dovecot for IMAP and POP3 access.
- TLS encryption for secure email communication.
- Mail account configuration and testing with Thunderbird.
- Email communication tests between different domains.

## Technologies and Tools

| Category | Technologies |
|---|---|
| Operating System | Ubuntu Linux |
| DNS | BIND9 |
| Secure File Transfer | vsftpd, FTPS, TLS |
| File Sharing | Samba, DFS, CIFS |
| Web Servers | Apache |
| Load Balancing | HAProxy |
| Synchronization | rsync |
| Email Services | Postfix, Dovecot |
| Security | SSL/TLS, certificates, authentication |
| Testing and Administration | curl, nslookup, OpenSSL, FileZilla, Thunderbird |

## Troubleshooting and Validation

During implementation, several configuration and integration challenges were addressed, including:

- Virtual FTP user authentication and permissions.
- Samba share mounting and access permissions.
- Postfix and Dovecot authentication and Maildir configuration.
- DNS mail exchange (MX) record configuration.
- HAProxy backend connectivity and SSL/TLS certificate issues.

Each service was tested individually and as part of the overall infrastructure to verify its operation and integration.

## Key Learning Outcomes

This project provided practical experience in:

- Linux server administration and service deployment.
- Network service configuration and troubleshooting.
- Secure file transfer and centralized file sharing.
- Reverse proxy configuration and load balancing.
- High-availability concepts and web service synchronization.
- Email server administration and secure communication.
- Integration of services across heterogeneous environments.

## Project Report

The complete technical report, written in French, is available in this repository:

**[ASR-Master1-Project-Report.pdf](ASR-Master1-Project-Report.pdf)**

## Disclaimer

This project was completed as part of the Master 1 Systems and Networks academic program at Université Alioune Diop de Bambey (UADB), for educational and practical purposes.
