# Nmap Web Port Scanner

## Project Overview

This repository documents the design and development of a web-based network port scanner integrating Python, Flask and Nmap.

The application was designed to allow authenticated users to submit authorised IPv4 targets, select a scan type, optionally schedule scans and review structured results through a browser-based interface.

> **Note:** This repository is a portfolio case study based on project documentation and screenshots.

![Project Overview](evidence/project-overview.png)

---

## System Architecture

![System Architecture](evidence/system-architecture.png)

The application follows a client-server workflow:

1. The user logs in through the browser.
2. The frontend collects the target IP address and scan options.
3. The Flask backend validates the request.
4. Nmap performs the authorised network scan.
5. Nmap output is saved in XML format.
6. The XML data is parsed into structured results.
7. Results are displayed through the frontend and stored for later retrieval.

---

## Technologies Used

- Python
- Flask
- Nmap
- HTML
- CSS
- XML parsing
- Database storage
- Session-based authentication

---

## Core Features

The application includes:

- IPv4 target input
- TCP scanning
- TCP SYN scanning
- UDP scanning
- Mandatory authorisation confirmation
- Optional scan scheduling
- Structured scan results
- Scan history
- Login and registration
- Session-based access control

---

## User Interface

![Scanner Interface](evidence/scan-interface.png)

The interface allows users to:

- Enter a target IPv4 address
- Select the required scan type
- Confirm they have permission to scan the target
- Optionally schedule a scan
- Review structured scan results

---

## Interface Design

![UI Design](evidence/ui-design.png)

HTML and CSS were used to create a clearer and more consistent interface.

The design uses structured sections, reusable styling, form feedback and a consistent visual theme to improve usability.

---

## Nmap Integration

![Nmap Integration](evidence/nmap-integration.png)

The application integrates Nmap through the Python backend.

The workflow is:

1. Receive validated scan parameters.
2. Execute Nmap through controlled subprocess calls.
3. Save Nmap results as XML.
4. Parse the XML output.
5. Extract port, protocol, state and service information.
6. Display the results in the browser.
7. Store scan information in the database.

---

## Security Controls

![Security Controls](evidence/security-controls.png)

Security controls implemented within the application include:

- IPv4 input validation
- Controlled subprocess execution to reduce command injection risk
- Hashed authentication details
- Session-based access control
- Mandatory authorisation confirmation before scanning
- Scan activity logging
- Removal of temporary XML files

These controls were included to reduce misuse and limit the application's scanning functionality to predefined actions.

---

## Authentication and Access Control

The application includes login and registration functionality.

Authenticated sessions are used to restrict access to the scanning dashboard.

Users are also required to confirm that they have authorisation to scan a target before a scan can begin.

---

## Scan Scheduling

The interface provides an optional scheduling feature where users can select a date and time for a future scan.

This allows scans to be configured in advance rather than requiring immediate execution.

---

## Scan Results and History

Scan results are presented in a structured format containing:

- Port
- Protocol
- State
- Service

Previous scan information is stored in the database and can be retrieved through the web interface.

---

## Testing and Validation

![Testing and Validation](evidence/testing-validation.png)

Testing covered:

- Login and registration
- Scan execution
- Scan scheduling
- IPv4 format validation
- Authorisation checkbox validation
- Email input validation
- Nmap XML parsing
- Display of parsed scan results
- Database storage and retrieval
- Injection attempts
- Unauthorised access attempts
- UI accessibility and responsiveness

---

## Skills Demonstrated

This project demonstrates practical experience with:

- Python development
- Flask web development
- Nmap integration
- HTML and CSS
- Network scanning
- Web application design
- Backend request processing
- IPv4 input validation
- XML parsing
- Database integration
- Authentication
- Session management
- Secure subprocess handling
- Security-focused application development
- Functional and security testing

---

## Future Improvements

![Future Improvements](evidence/future-improvements.png)

Potential improvements identified during evaluation include:

### Security

- Role-based access control
- Rate limiting
- Extended logging and audit trails

### Functionality

- Custom port range selection
- Additional scan types
- Hostname resolution
- Real-time scan progress indicators
- PDF/CSV export
- Nmap script integration
- OS detection

### Deployment and Scalability

- Docker containerisation
- Controlled cloud deployment
- Background task queues for concurrent scans
- Improved cross-platform compatibility


Users should only scan systems they own or have explicit permission to test.
