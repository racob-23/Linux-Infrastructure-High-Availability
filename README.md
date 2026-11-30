\# Linux Infrastructure and High Availability



\## Project Overview



This project involved designing, deploying, configuring, and testing a complex Linux-based IT infrastructure for an enterprise environment.



The objective was to implement multiple network and system services with a focus on security, centralized authentication, service availability, and interoperability.



\## Academic Context



\- \*\*Institution:\*\* Université Alioune Diop de Bambey (UADB)

\- \*\*Faculty:\*\* UFR SATIC

\- \*\*Department:\*\* Information and Communication Technologies

\- \*\*Program:\*\* Master 1 – Systems and Networks

\- \*\*Project:\*\* Advanced Systems Administration (ASR)

\- \*\*Supervisor:\*\* Mr. Sada Anne

\- \*\*Author:\*\* Bocar NIASSE



\## Implemented Services



\### 1. DNS Server – BIND9

\- Installation and configuration of a primary DNS server.

\- Internal domain and name resolution.

\- DNS testing with nslookup.



\### 2. Secure FTP – FTPS

\- Deployment of vsftpd with explicit FTP over TLS.

\- Virtual user authentication.

\- Secure file transfer testing with curl and FileZilla.



\### 3. Distributed File Sharing – Samba/DFS

\- Configuration of centralized file sharing.

\- Public and private shared directories.

\- Authentication and access control.

\- Linux and Windows client access testing.



\### 4. Web Load Balancing and High Availability

\- Deployment of HAProxy as a load balancer.

\- Configuration of two Apache web servers.

\- HTTPS and SSL/TLS certificates.

\- Round-robin load balancing.

\- Web content synchronization using rsync.

\- Testing traffic distribution between backend servers.



\### 5. Email Server – Postfix and Dovecot

\- SMTP mail server configuration with Postfix.

\- IMAP and POP3 services with Dovecot.

\- TLS encryption.

\- Email account configuration and testing with Thunderbird.

\- Communication testing between different domains.



\## Technologies and Tools



\- \*\*Operating System:\*\* Ubuntu Linux

\- \*\*DNS:\*\* BIND9

\- \*\*FTP:\*\* vsftpd, FTPS, TLS

\- \*\*File Sharing:\*\* Samba, DFS, CIFS

\- \*\*Web Server:\*\* Apache

\- \*\*Load Balancer:\*\* HAProxy

\- \*\*Synchronization:\*\* rsync

\- \*\*Email:\*\* Postfix, Dovecot

\- \*\*Security:\*\* SSL/TLS, certificates, authentication

\- \*\*Testing Tools:\*\* curl, nslookup, OpenSSL, FileZilla, Thunderbird



\## Troubleshooting and Validation



The project also involved identifying and resolving configuration issues related to:



\- Virtual FTP authentication and permissions.

\- Samba share mounting and access.

\- Postfix/Dovecot authentication and Maildir configuration.

\- DNS mail exchange records.

\- HAProxy backend connectivity and SSL/TLS certificates.



Each implemented service was tested to validate its functionality.



\## Project Report



The complete technical report is available in French:



\*\*`ASR-Master1-Project-Report.pdf`\*\*



\## Disclaimer



This project was developed as part of the Master 1 Systems and Networks academic program at UADB for educational and practical purposes.

