# Network and Host-Based Intrusion Detection with Forensic Evidence Preservation

## Project Overview

This project is a Python-based security monitoring prototype developed in Google Colab. It combines network traffic analysis, host authentication monitoring, event correlation, and digital forensic evidence preservation to identify suspicious activities and assess potential security incidents.

The system analyzes synthetic network traffic and authentication logs, detects suspicious patterns, assigns risk levels, correlates network and host events using source IP addresses, and generates incident reports with SHA-256 evidence integrity verification.

The project demonstrates how multiple security monitoring activities can be integrated into one workflow to support incident detection, investigation, and evidence preservation.

## Objectives

- Detect suspicious patterns in network traffic.
- Identify potential port scanning and suspicious port activity.
- Monitor unusually high network traffic.
- Detect repeated failed network connections.
- Analyze failed host authentication attempts.
- Correlate network and host events using source IP addresses.
- Classify incidents according to their severity.
- Generate incident reports and recommended response lists.
- Preserve evidence integrity through SHA-256 hashing.
- Create an incident timeline for investigation and review.

## Project Modules

### 1. Network Intrusion Detection

The network monitoring module analyzes network traffic records to identify suspicious activities.

Detection rules include:

- **Port Scan Detection:** Identifies source IP addresses accessing 15 or more different destination ports within 60 seconds.
- **Suspicious Port Detection:** Flags activity involving predefined ports associated with potentially risky services.
- **High Traffic Detection:** Identifies source IP addresses generating at least 10 MB of traffic within a rolling 60-second window.
- **Repeated Failed Connection Detection:** Identifies 10 or more failed network connections from the same source IP within five minutes.

The module also calculates network risk levels based on detected activities.

### 2. Host Security Monitoring

This module analyzes synthetic host authentication logs to identify repeated failed login attempts.

It classifies host activity according to failed login counts:

- **High Risk:** 10 or more failed login attempts.
- **Medium Risk:** 5–9 failed login attempts.
- **Low Risk:** Fewer than 5 failed login attempts.

The purpose is to identify potentially suspicious authentication activity without duplicating a complete SSH log analysis system.

### 3. Network and Host Event Correlation

This module combines network detection results and host authentication findings using the same source IP address.

It applies the following incident severity logic:

- **Critical:** Suspicious network activity and at least 5 failed host login attempts from the same source IP.
- **High:** Suspicious activity detected in either network monitoring or host monitoring, with a high-risk classification.
- **Medium:** Suspicious activity detected in either monitoring area, with a medium-risk classification.
- **Low:** No qualifying suspicious activity.

A critical incident requires both network and host indicators. Activity detected in only one monitoring area is never classified as Critical.

### 4. Digital Forensic Evidence Preservation

This module supports incident investigation and evidence integrity checking.

Its functions include:

- Generating structured incident reports.
- Creating SHA-256 hashes for generated evidence files.
- Verifying file integrity using stored hash values.
- Detecting modifications to evidence files.
- Generating an incident timeline.
- Producing a recommended blocklist for analyst review.

The recommended blocklist is a review list only; the project does not automatically block IP addresses.

## Technologies and Tools

- **Python** – Core programming language.
- **Google Colab** – Development and execution environment.
- **Pandas** – Data processing and analysis.
- **NumPy** – Data generation and detection logic.
- **Matplotlib** – Data visualization.
- **Hashlib** – SHA-256 hashing and integrity verification.
- **ipaddress** – Validation of source and destination IP addresses.
- **CSV** – Storage of detection results, reports, and evidence records.

## Dataset

The project uses synthetic data created for testing and evaluation.

| Dataset | Records |
|---|---:|
| Network Traffic | 1,500 |
| Host Authentication Logs | 198 |

The network dataset contains normal traffic and simulated suspicious activity, including port scans, suspicious port access, high traffic, and repeated failed connections.

No real organizational network traffic or personal authentication data is required.

## Project Results

The completed system produced the following results:

| Metric | Result |
|---|---:|
| Network Records Analyzed | 1,500 |
| Host Authentication Events | 198 |
| Correlated Incidents | 11 |
| Critical Incidents | 3 |
| High Incidents | 3 |
| Medium Incidents | 5 |
| CSV Reports Generated | 11 |
| Graphs Generated | 4 |
| Validation Tests Passed | 8/8 |

The detection results matched the synthetic dataset's expected categories, with 100% category agreement in the implemented validation test. No normal network records were incorrectly flagged in that test dataset. Because the synthetic data was designed around the detection rules, these results do not indicate real-world accuracy.

All eight validation checks passed, including dataset size, port scan detection, normal traffic false-positive checks, incident correlation rules, and evidence integrity verification.

## Generated CSV Reports

The project generates 11 CSV reports:

1. `network_traffic.csv` – Synthetic network traffic dataset.
2. `network_detection_results.csv` – Network detection results.
3. `network_risk_assessment.csv` – Risk assessment by source IP.
4. `host_authentication_logs.csv` – Synthetic authentication logs.
5. `host_detection_results.csv` – Host authentication detection results.
6. `correlated_incidents.csv` – Combined network and host incidents.
7. `incident_reports.csv` – Structured incident reports.
8. `evidence_hashes.csv` – SHA-256 hashes of evidence files.
9. `incident_timeline.csv` – Timeline of detected network and host events.
10. `recommended_blocklist.csv` – IP addresses recommended for analyst review.
11. `validation_results.csv` – Results of project validation tests.

## Data Visualizations

Four graphs are generated to summarize the analysis:

1. `detection_by_category.png` – Distribution of detected activity categories.
2. `network_risk_distribution.png` – Distribution of network risk levels.
3. `top_attacker_ips.png` – Source IP addresses with the highest detected activity.
4. `incident_timeline.png` – Incident timeline and severity overview.

## How to Run the Project

1. Open the project notebook in Google Colab.
2. Run the notebook cells in their intended order.
3. Allow the notebook to generate the synthetic datasets.
4. Execute the preprocessing and detection modules.
5. Run host monitoring and event correlation.
6. Execute forensic evidence preservation and verification.
7. Run the validation tests.
8. Review the generated CSV reports and graphs in the `project_outputs` directory.

**Notebook:** `Network_Host_Intrusion_Detection.ipynb`

## Limitations

- The project uses synthetic datasets rather than live network traffic.
- It is an offline, rule-based detection prototype, not a production-grade IDS.
- Detection results depend on the predefined rules and thresholds.
- Correlation matches events by source IP without a time window, so shared or NAT addresses could cause wrong matches.
- SHA-256 verification checks whether files have changed after hashing; it does not provide immutable storage or a complete forensic chain-of-custody system.
- The recommended blocklist requires human review and does not perform automatic firewall actions.

## Conclusion

This project demonstrates an integrated approach to network and host security monitoring, incident correlation, risk classification, and forensic evidence integrity verification.

By combining these four areas in a single Python-based workflow, the system provides a practical demonstration of defensive security analysis and incident investigation concepts relevant to Network and System Security.

