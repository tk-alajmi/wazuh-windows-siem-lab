![Wazuh Windows Security Monitoring Lab banner](https://raw.githubusercontent.com/tk-alajmi/wazuh-windows-siem-lab/c4dc5ca/banner.gif)

# Wazuh Windows Security Monitoring Lab

![Wazuh 5.0.0](https://img.shields.io/badge/Wazuh-5.0.0-2f81f7?style=flat-square) ![Windows 11](https://img.shields.io/badge/Windows-11-0078d4?style=flat-square) ![One endpoint](https://img.shields.io/badge/Scope-one%20endpoint-0f9d94?style=flat-square) ![Lab validation](https://img.shields.io/badge/Lab-4625%20%2B%20FIM-2da44e?style=flat-square)

**Validated:** One controlled Windows 4625 event and a corresponding Wazuh finding, along with FIM findings for file creation, modification and deletion.

**Not tested:** Repeated failure correlation or outbound notifications.

[Architecture](#architecture) · [Failed logon](#test-1-failed-logon-correlation) · [File integrity](#test-2-file-integrity-monitoring) · [Evidence](#evidence) · [Reproduce](#reproduce-and-extend) · [Investigation guide](#investigation-guide) | [Walkthrough](#lab-walkthrough-from-deployment-to-evidence)

I connected a Windows 11 endpoint to Wazuh 5.0.0 and tested failed logon events and file integrity monitoring (FIM).

## Architecture

Windows 11 host / endpoint → Wazuh Windows agent → VirtualBox host only network → Wazuh manager, indexer and dashboard in the appliance.

The dashboard is accessed locally. This lab was built for testing and does not represent a production deployment.

![Diagram of the lab collection path from the Windows host and agent to the appliance and dashboard](07-lab-collection-themed.gif)

## Build and verification

I compared the official Wazuh 5.0.0 OVA checksum with the SHA 512 checksum provided by the vendor before importing the appliance. Before the first boot, I configured the VM with 4 vCPUs, 8 GiB of RAM, VMSVGA, a UTC hardware clock and the existing host only adapter.

I installed the signed Windows MSI and confirmed that agent 002 appeared active in the dashboard.

## Test 1: failed logon correlation

I used the Run as different user option with a fictitious local account to generate one controlled failed logon attempt.

Event Viewer recorded Windows Security Event 4625 at 09:14:06 local time on 26 Dec 2026 with logon type 2, status `0xC000006D` and substatus `0xC0000064` (unknown user).

Discover showed one event with `event.code` 4625 at 09:14:09.993, with an authentication failure and `error.code` 0xc0000064.

Threat Hunting > Findings later showed a low severity finding for `SIEMLabInvalid` from the `windows` integration. The finding details matched the event code, authentication failure and original source timestamp.

This confirmed that Wazuh generated a finding for the failed logon. Outbound notifications and repeated failure correlation were not tested.

![Diagram of the correlated failed logon evidence chain](08-failed-logon-themed.gif)

**Triage:** This isolated failure was generated intentionally. It does not indicate a brute force attack. In a real investigation, I would compare the account, source, logon type, frequency of failures and any subsequent successful logons before deciding whether to escalate.

## Test 2: file integrity monitoring

I created `C:\SIEM-Lab\watch`, backed up the agent configuration and added `<directories realtime="yes">C:\SIEM-Lab\watch</directories>` inside the existing `syscheck` block of `ossec.conf`.

After restarting the agent, I confirmed that the dashboard listed the directory.

I created, edited and deleted a controlled text file. FIM Findings showed created, modified and deleted events for `fim-test.txt`. Renaming the temporary file also generated created and deleted findings.

The deletion appeared after a later refresh, illustrating the delay between the file change and its appearance in the dashboard.

## Evidence

Host and network identifiers are blanked out in the event and agent images. Pointers were removed from three screenshots, and the FIM image was cropped to show the relevant finding fields.

**1. Appliance settings**

![VM settings](01-vm-configuration.png)

**2. Active agent**

![Agent summary](02-agent-active.png)

**3. Windows source event**

![Security 4625](https://raw.githubusercontent.com/tk-alajmi/wazuh-windows-siem-lab/fdbaab2/03-windows-4625.png)

**4. Indexed Wazuh event**

![Discover 4625](https://raw.githubusercontent.com/tk-alajmi/wazuh-windows-siem-lab/f8dce78/04-wazuh-4625-event.png)

**5. FIM findings**

![FIM change findings](05-fim-findings.png)

**6. Failed logon finding**

![Wazuh finding](https://raw.githubusercontent.com/tk-alajmi/wazuh-windows-siem-lab/f8dce78/06-wazuh-4625-finding.png)

## Reproduce and extend

Follow the linked VM and Windows agent guides to set up a lab using a host only network. The steps below cover the test endpoint, failed logon and FIM checks.

## Method and validation

1. Verify the OVA checksum and import the appliance into VirtualBox. Before the first boot, configure the VM resources and attach it to a host only network. Start the appliance, complete the initial login setup and open the local dashboard.

2. Install the signed Windows agent, enroll it using a temporary token that can only be used once and start the service. Confirm that the endpoint appears active in the dashboard. Keep tokens and credentials out of the collected evidence.

3. Generate one controlled failed local logon. Compare Windows Security Event 4625 in Event Viewer with the corresponding event in Discover, recording the timestamp, logon type and status. Validate ingestion and alerting separately. In Threat Hunting > Findings, inspect the event fields of the matching finding.

4. Create the watch folder, back up the agent configuration, add the realtime directory entry and restart the agent. Make controlled file changes and check FIM Findings for each observed action, allowing time for indexing.

## Limitations and next steps

I tested one endpoint and one appliance in a lab environment. A single 4625 event generated a low severity finding. Repeated failure correlation and outbound notification delivery were not tested.

The next steps are to expand the test matrix and document retention and access controls.

## References

- [Wazuh virtual machine deployment](https://documentation.wazuh.com/current/deployment-options/virtual-machine/virtual-machine.html)
- [Wazuh operating system log collection](https://documentation.wazuh.com/current/user-manual/capabilities/log-data-collection/configuring-log-collection/configuration.html)
- [Wazuh file integrity monitoring](https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/index.html)

## Investigation guide

I checked the source event in Event Viewer, the indexed event in Discover and the finding in Threat Hunting. Matching the event code, account and timestamp allowed me to connect the three records.

The finding alone does not verify notification delivery or repeated failure correlation.

### Read a failed logon

Event 4625 records a failed logon. In this test, logon type 2 indicates an interactive logon. Status `0xC000006D` indicates an authentication failure, while substatus `0xC0000064` identifies an unknown user.

I used a fictitious account to generate the event under controlled conditions. The failure does not indicate an attack.

During triage, compare the account, source when available, logon type, status, frequency and any subsequent successful 4624 events. Normalize time zones before comparing records. Preserve the original event and finding fields and avoid drawing conclusions about intent from a single failure.

### Interpret file integrity results

After creating the directory and backing up the configuration, I added `<directories realtime="yes">C:\SIEM-Lab\watch</directories>` to the agent's existing `syscheck` block.

I restarted the agent, then created and edited a benign file. FIM Findings showed created, modified and deleted events. Renaming the temporary file produced additional creation and deletion records. The deletion appeared after a later refresh.

Compare the path, action and timestamp with the test record. A file change finding alone does not establish who made the change or why.

### Practical verification and troubleshooting

For a repeatable test, record the intended action, endpoint, local and UTC times, and expected result before making a benign change.

If the agent is inactive, check its service, enrollment and connectivity to the appliance.

If Event 4625 is missing, first confirm that it exists in the Windows Security log. Then check event collection, agent status, the selected time range and any filters in Discover.

If FIM results are missing, verify the exact monitored path and `syscheck` entry. Restart the agent after making configuration changes and allow time for indexing before refreshing the dashboard.

After testing, restore the original configuration from the backup and remove only the lab test files if monitoring is no longer needed.

### Validation matrix

| Checkpoint | Observed result | Evidence |
| --- | --- | --- |
| Appliance | Compared the SHA 512 checksum with the vendor value. Configured the VM with 4 vCPUs, 8 GiB of RAM and a host only adapter | [VM settings](01-vm-configuration.png) |
| Agent | Windows agent 002 appeared active | [Agent summary](02-agent-active.png) |
| Failed logon | One 4625 source event, an indexed event and a low severity finding | [Windows](03-windows-4625.png) · [Discover](04-wazuh-4625-event.png) · [Finding](06-wazuh-4625-finding.png) |
| File integrity | Creation, modification and deletion findings, with additional records from renaming the file and a delay before the deletion appeared | [FIM findings](05-fim-findings.png) |
| Repeated failures and delivery | Not tested in this lab | Planned for future testing |

### Architecture and boundaries

The Windows 11 machine serves as both the VirtualBox host and the monitored endpoint. Its Wazuh agent collects configured Windows events and FIM data. The existing host only network connects the endpoint to the appliance.

The appliance combines the manager, indexer and dashboard roles. Analysis produces findings, indexed records support searches and the dashboard presents the results for review.

This setup is useful for learning how to collect and correlate security events. Testing one endpoint and one appliance does not establish production scalability, availability, retention, access controls or network hardening.

### Next experiments (planned)

I plan to test repeated authentication failures within a defined scope, using a single benign failure as a control. I also plan to measure the delay between the source event and indexing across several trials, verify notification delivery separately from finding generation, and document retention, access and backup choices.

For each test, I will record the expected and observed results and collect sanitized evidence. These experiments have not yet been completed.

## Lab walkthrough: from deployment to evidence

This walkthrough covers the setup and traces both tests from the endpoint to Wazuh.

### 1. Prepare the appliance and endpoint

The Windows 11 machine served as both the VirtualBox host and the monitored endpoint. I checked the official Wazuh 5.0.0 OVA against the vendor's SHA 512 checksum before importing it.

Before the first boot, I configured the appliance with 4 vCPUs, 8 GiB of RAM, VMSVGA, a UTC hardware clock and the existing host only adapter. I accessed the dashboard locally. This configuration was intended for a lab environment.

I installed the signed Windows MSI and enrolled the agent using a temporary token that could only be used once. Agent 002 appeared active in the dashboard.

An active status confirms connectivity but does not guarantee that every event or file change is being collected. Credentials and private host identifiers are excluded from this repository.

### 2. Trace a failed logon

I generated a controlled local logon failure using a fictitious account. Event Viewer recorded Windows Security Event 4625 with interactive logon type 2 and a substatus indicating an unknown user.

Discover showed the corresponding event with authentication failure details. Threat Hunting > Findings showed a low severity finding from the Windows integration with matching event fields and source time.

For a repeatable comparison, record the endpoint, test account, local and UTC times, logon type, status and substatus before searching. Match those fields across the source event, Discover and the finding. An event count alone provides limited evidence.

If the source event exists but the search returns no results, check the time range, filters, agent health and event collection before drawing a conclusion.

### 3. Trace file integrity changes

I created the watch directory first, then backed up the existing agent configuration and added the directory entry inside its `syscheck` block. After restarting the agent, I confirmed that the dashboard listed the directory.

I created, edited and deleted a benign file. FIM Findings displayed all three actions. Renaming the temporary file produced additional creation and deletion records, and the deletion appeared after a later refresh.

When repeating the test, record the path and time of each action and compare them with the path, action and timestamp in the corresponding finding. Allow time for indexing before refreshing the dashboard.

A finding confirms that a monitored object changed. It does not establish who made the change or why. Review the endpoint context and any authorized change records before treating the activity as suspicious.

### Example triage note

The test produced a Windows 4625 event, an indexed event and a low severity finding. The activity was generated intentionally under controlled conditions. No evidence of compromise or brute force activity was established by this test. Repeated failure correlation and notification delivery were not tested.

For an unexpected failure, I would investigate the account and source, the frequency of failures, other related authentication attempts and any subsequent successful 4624 events.

Normalize timestamps and preserve the original records. Escalation should depend on the surrounding evidence and local procedures. A single finding from this lab is insufficient to determine whether escalation is necessary.

### Troubleshooting by checkpoint

If the source event is absent, check the intended endpoint, Windows Security log and audit settings first.

If the event exists but Discover returns no results, check the agent service, enrollment, connectivity, event collection, time range and filters. Allow time for indexing.

If the event is indexed but no finding appears, inspect the integration and the Findings view separately.

For missing FIM results, verify the monitored path and `syscheck` entry, restart the agent after any configuration changes and refresh the dashboard.

### Reusable test record

For each new scenario, document the following:

- Test objective
- Endpoint and software versions
- Authorized action
- File path or account
- Local and UTC times
- Expected source event, indexed event and finding
- Actual result
- Evidence link
- Any differences between expected and observed results

Mark each checkpoint as observed, not observed or not tested. This helps distinguish successful event collection from successful alert delivery.
