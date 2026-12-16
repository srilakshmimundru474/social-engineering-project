# Meridian Outfitters – Social Engineering Red-Team Engagement

## Project Overview

The **Meridian Outfitters Red-Team Engagement** is a controlled cybersecurity project designed to simulate social engineering attacks in a safe, isolated laboratory environment.

The project focuses on understanding how attackers use Open-Source Intelligence (OSINT), psychological influence techniques, phishing simulations, and voice-based social engineering (vishing) to exploit human vulnerabilities.

The engagement uses a fictional outdoor equipment retailer, Meridian Outfitters, as its target organization. All activities are conducted within a locally hosted lab using fabricated identities and simulated data.

The primary goal is to evaluate potential human-related security weaknesses, analyze simulated campaign behavior, and develop practical recommendations to improve organizational security awareness.

## Objectives

- Establish a secure and isolated cybersecurity testing environment.
- Perform OSINT reconnaissance to identify publicly exposed organizational information.
- Analyze document metadata and identify potential information disclosures.
- Build structured target profiles using fabricated laboratory data.
- Apply PII redaction techniques to protect sensitive information.
- Develop realistic social engineering pretexts using psychological influence principles.
- Create and execute controlled phishing simulations.
- Analyze campaign results using conversion funnels and statistical comparisons.
- Design a simulated vishing scenario and map the attack lifecycle.
- Prepare an executive report with findings, remediation recommendations, and security improvements.

## Technologies Used

The project uses the following tools and technologies:

| Technology | Purpose |
|---|---|
| Docker | Containerized laboratory environment |
| Docker Compose | Managing laboratory services |
| GoPhish | Phishing simulation and campaign management |
| MailHog | Capturing simulated email traffic |
| Python 3 | Reconnaissance automation and data analysis |
| Requests | HTTP requests and data collection |
| BeautifulSoup | HTML parsing and information extraction |
| Pandas | Data processing and statistical analysis |
| Matplotlib | Generating analytical charts |
| Git | Version control |
| ExifTool | Document metadata extraction |
| theHarvester | OSINT methodology and reconnaissance |
| Graphviz | Attack lifecycle visualization |
| MITRE ATT&CK | Mapping techniques to a recognized security framework |

## Project Workflow

The engagement follows a structured 10-day methodology.

### Day 1 – Workstation Setup and Threat Modeling
- Configure and verify the workstation.
- Install the required tools and dependencies.
- Prepare the laboratory environment.
- Establish Rules of Engagement (RoE).
- Develop an initial threat model.
- Map project objectives to MITRE ATT&CK techniques.

### Day 2 – Laboratory Infrastructure
- Configure Docker-based laboratory services.
- Deploy GoPhish and MailHog.
- Connect the fictional target environment.
- Restrict all services to the local loopback interface.
- Verify simulated email delivery and capture.

### Day 3 – OSINT and Reconnaissance
- Perform HTTP header fingerprinting.
- Enumerate exposed paths and application information.
- Inspect document metadata.
- Identify fictional employee information.
- Automate information extraction using Python.

### Day 4 – Dossier Building and PII Redaction
- Consolidate reconnaissance findings.
- Build individual target profiles.
- Develop a Python-based redaction mechanism.
- Replace identifying information with consistent tokens.
- Perform automated checks to prevent sensitive information leakage.

### Day 5 – Pretext Engineering
- Study psychological influence principles.
- Develop multiple social engineering scenarios.
- Connect scenarios to reconnaissance findings.
- Evaluate pretexts based on plausibility and relevance.
- Select two scenarios for controlled simulation.

### Day 6 – Phishing Simulation Development
- Configure GoPhish sending profiles.
- Create simulated recipient groups.
- Develop email templates.
- Prepare corresponding landing pages.
- Ensure all campaign activities remain within the laboratory.

### Day 7 – Campaign Execution
- Generate modeled user-behavior datasets.
- Launch controlled phishing simulations.
- Capture campaign telemetry.
- Record simulated user interactions.
- Preserve campaign data for analysis.

### Day 8 – Campaign Analysis
- Analyze phishing campaign results.
- Calculate conversion funnel metrics.
- Compare the effectiveness of two simulated pretexts.
- Perform statistical analysis using a z-test.
- Evaluate susceptibility patterns and document findings.

### Day 9 – Vishing and Attack Lifecycle Analysis
- Design a simulated voice-based social engineering scenario.
- Document the relevant stages of the attack lifecycle.
- Map identified techniques to MITRE ATT&CK.
- Generate an attack lifecycle diagram.

### Day 10 – Reporting and Laboratory Teardown
- Prepare the executive engagement report.
- Document findings and supporting evidence.
- Develop a remediation matrix.
- Include campaign analytics and ATT&CK mappings.
- Shut down the laboratory infrastructure.
- Securely destroy raw dossier information and redaction keys.
- Prepare the final project submission.

## Security and Ethical Considerations

This project is strictly designed for authorized educational and defensive cybersecurity testing.

The following rules are mandatory:

- **Localhost Only:** All laboratory services must bind to `127.0.0.1`.
- **Fabricated Data:** Only fictional identities, email addresses, and test information are permitted.
- **No Real-World Targeting:** Real organizations, employees, domains, and mailboxes are out of scope.
- **PII Protection:** Personal identifiers must be tokenized before information is shared.
- **Data Confidentiality:** Raw reconnaissance dossiers and redaction keys must remain private.
- **Immediate Halt:** The safeword `HALT-MERIDIAN` immediately stops the engagement.
- **Emergency Shutdown:** The command `docker compose down -v` is used to stop and remove the laboratory services and associated Compose-managed volumes.

All testing must remain within the authorized laboratory environment.

## Expected Deliverables

The completed engagement produces:

- Signed Rules of Engagement documentation.
- Initial threat model and MITRE ATT&CK scope mapping.
- Reconnaissance findings and automated extraction results.
- Redacted target dossiers and leak-check evidence.
- Social engineering pretext documentation.
- Phishing email templates and simulation landing pages.
- Campaign telemetry and modeled behavior datasets.
- Conversion funnel charts and A/B statistical analysis.
- Vishing scenario and attack lifecycle diagram.
- Executive engagement report.
- Remediation matrix.
- Data destruction and laboratory teardown evidence.

## Expected Outcomes

By completing this project, the engagement demonstrates:

1. Practical understanding of OSINT and information gathering.
2. The ability to identify information disclosure through document metadata.
3. Knowledge of social engineering techniques and psychological influence.
4. Experience developing controlled phishing simulations.
5. Understanding of campaign telemetry and user-behavior analysis.
6. Ability to apply statistical methods to cybersecurity findings.
7. Familiarity with MITRE ATT&CK technique mapping.
8. The ability to communicate security risks through professional reporting.
9. Understanding of privacy protection and secure data handling.

## Conclusion

The Meridian Outfitters Social Engineering Red-Team Engagement demonstrates how information gathering, human psychology, and simulated attack techniques can be combined to evaluate organizational security awareness.

By following a structured testing methodology, the project highlights potential security weaknesses while maintaining a controlled and ethical environment.

The final outcome is not simply a collection of technical exercises, but a complete red-team engagement that emphasizes evidence-based findings, measurable analysis, risk mitigation, and actionable security recommendations.

---

**Project:** Meridian Outfitters Social Engineering Red-Team Engagement  
**Category:** Cybersecurity | Ethical Hacking | Social Engineering  
**Environment:** Isolated Local Laboratory  
**Duration:** 10 Days  
**Framework:** MITRE ATT&CK  
**Purpose:** Educational and Defensive Security Testing
