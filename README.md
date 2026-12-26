# Wazuh Windows Security Monitoring Lab

A hands-on, single-host defensive lab connecting a Windows endpoint to Wazuh 5.0.0. It demonstrates appliance deployment, agent enrollment, Windows Security event ingestion, and file integrity monitoring (FIM).

## Architecture

Windows 11 host / endpoint -> Wazuh Windows agent -> VirtualBox host-only network -> Wazuh manager, indexer and dashboard in the appliance. The dashboard is accessed locally. This is a lab, not a production deployment.

## Build and verification

The official Wazuh 5.0.0 OVA was compared with the vendor SHA-512 checksum before import. Before first boot, the VM was set to 4 vCPUs, 8 GiB RAM, VMSVGA, a UTC hardware clock and the existing host-only adapter. The signed Windows MSI was installed and agent 002 appeared active.

## Test 1: failed logon correlation

One controlled Run as different user attempt used a fictitious local account. Event Viewer recorded Security 4625 at 09:14:06 local on 26 Dec 2026: logon type 2, status 0xC000006D, substatus 0xC0000064 (unknown user). Discover showed one event.code 4625 at 09:14:09.993 with authentication-failure and error.code 0xc0000064. Threat Hunting > Findings later showed a low-level `Logon failed - SIEMLabInvalid` finding from the `windows` integration. Its  details linked to event.code 4625, authentication-failure, and the same source time. This validates a finding, not an outbound notification or repeated-failure correlation.

Triage: this isolated failure was generated intentionally; it is not evidence of a brute-force attack. In a real investigation, compare the account, source, logon type, repeated failures and any subsequent successes before escalating.

## Test 2: file integrity monitoring

Created C:\SIEM-Lab\watch, backed up the agent configuration, and added `<directories realtime="yes">C:\SIEM-Lab\watch</directories>` inside the existing syscheck block  of ossec.conf. After restarting the agent, the dashboard listed the directory. A controlled text file was created and edited; FIM Findings showed created, modified and deleted events for fim-test.txt.  The temporary filename's rename also generated created and deleted findings. The deletion appeared after a later refresh, illustrating indexing delay.

## Evidence

These are genuine lab captures. Selected host and network identifiers were blanked in the event and agent images; the FIM image is cropped to the finding fields.

**1. Appliance settings** ![VM settings](01-vm-configuration.png)

**2. Active agent** ![Agent summary](02-agent-active.png)

**3. Windows source event** ![Security 4625](03-windows-4625.png)

**4. Indexed Wazuh event** ![Discover 4625](04-wazuh-4625-event.png)

**5. FIM findings** ![FIM change findings](05-fim-findings.png)

**6. Failed-logon finding** ![Wazuh finding](06-wazuh-4625-finding.png)

## Reproduce and extend

Follow the official VM and Windows agent guides, verify downloaded artifacts, isolate the appliance on a host-only adapter, and enroll a test endpoint. Create the watch directory before adding it to the agent's syscheck configuration at C:\Program Files (x86)\ossec-agent\ossec.conf; restart the agent. Generate only controlled test activity and compare source timestamps and fields with Discover and FIM Findings.

## Method and validation

1. Import the checksum-verified OVA in VirtualBox. Before first boot, configure the VM resources and attach it to a host-only network. Boot and complete the appliance's first-login setup, then open its local dashboard.
2. Install the signed Windows agent, enroll it with a short-lived single-use token and start the service. Confirm the endpoint is active in the dashboard. Keep tokens and credentials out of evidence.
3. Generate one controlled failed local logon. Compare Event Viewer Security 4625 with Discover, recording the timestamp, logon type and status. Treat ingestion and alerting as separate validation goals. In Threat Hunting > Findings, inspect the matching finding's event fields.
4. Create the watch folder, back up the agent configuration, add the realtime directory entry and restart the agent. Make controlled file changes and check FIM Findings for each observed action, allowing for indexing delay.

## Limitations and next steps

One endpoint and one appliance were tested. This is not a production SOC. A single 4625 generated a low-level finding; repeated-failure correlation and outbound notification delivery were not tested. Next: extend the test matrix and document retention and access controls.

## References

- [Wazuh virtual machine deployment](https://documentation.wazuh.com/current/deployment-options/virtual-machine/virtual-machine.html)
- [Wazuh operating-system log collection](https://documentation.wazuh.com/current/user-manual/capabilities/log-data-collection/configuring-log-collection/configuration.html)
- [Wazuh file integrity monitoring](https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/index.html)