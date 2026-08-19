# LIVE-SIEM-ENDPIONT-VERIFICATION
Verification of an endpoint connected to the security monitoring tool.
To validate that the monitoring fabric is successfully ingesting telemetry from the asset tier, I captured and parsed a live security state event within the central Wazuh manager:
Wazuh event log decoding telemetry from endpoint ID 005 (JAM) routed to the Kali Linux monitoring master.

#### Event Analysis Summary:
* **Incident Classification:** Informational State Update (`rule.level: 3`)
* **Trigger Mechanism:** Core agent daemon initiation (`rule.id: 503` / "Wazuh agent started")
* **Compliance Alignment:** Telemetry automatically parsed and mapped across multiple auditing frameworks including **NIST SP 800-53 (AU.6/14)** and **PCI-DSS (10.6.1)**, proving system validation for compliance audit tracking.

