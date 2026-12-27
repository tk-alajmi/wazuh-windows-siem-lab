![Wazuh Windows Security Monitoring Lab banner](https://raw.githubusercontent.com/tk-alajmi/wazuh-windows-siem-lab/c4dc5ca/banner.gif)

# Wazuh Windows Security Monitoring Lab
![Wazuh 5.0.0](https://img.shields.io/badge/Wazuh-5.0.0-2f81f7?style=flat-square) ![Windows 11](https://img.shields.io/badge/Windows-11-0078d4?style=flat-square) ![One endpoint](https://img.shields.io/badge/Scope-one%20endpoint-0f9d94?style=flat-square) ![Lab validation](https://img.shields.io/badge/Lab-4625%20%2B%20FIM-2da44e?style=flat-square)

**Validated:** one controlled Windows 4625 event and a Wazuh finding, plus FIM create, modify and delete findings. **Not tested:** repeated failure correlation or outbound notifications.

[Architecture](#architecture) · [Failed logon](#test-1-failed-logon-correlation) · [File integrity](#test-2-file-integrity-monitoring) · [Evidence](#evidence) · [Reproduce](#reproduce-and-extend) · [Investigation guide](#investigation-guide) | [Walkthrough](#lab-walkthrough-from-deployment-to-evidence)

A practical, single host defensive lab connecting a Windows endpoint to Wazuh 5.0.0. It demonstrates appliance deployment, agent enrollment, Windows Security event ingestion, and file integrity monitoring (FIM).

## Architecture

Windows 11 host / endpoint → Wazuh Windows agent → VirtualBox host only network → Wazuh manager, indexer and dashboard in the appliance. The dashboard is accessed locally. This is a lab, not a production deployment.

![Diagram of the lab collection path from the Windows host and agent to the appliance and dashboard](07-lab-collection-path.PNG)

## Build and verification

The official Wazuh 5.0.0 OVA was compared with the vendor SHA 512 checksum before import. Before first boot, the VM was set to 4 vCPUs, 8 GiB RAM, VMSVGA, a UTC hardware clock and the existing host only adapter. The signed Windows MSI was installed and agent 002 appeared active.

## Test 1: failed logon correlation

One controlled Run as different user attempt used a fictitious local account. Event Viewer recorded Security 4625 at 09:14:06 local on 26 Dec 2026: logon type 2, status 0xC000006D, substatus 0xC0000064 (unknown user). Discover showed one event.code 4625 at 09:14:09.993 with authentication-failure and error.code 0xc0000064. Threat Hunting > Findings later showed a low level `Logon failed - SIEMLabInvalid` finding from the `windows` integration. Its  details linked to event.code 4625, authentication-failure, and the same source time. This validates a finding, not an outbound notification or repeated failure correlation.

![Diagram of the controlled failed-logon evidence chain](08-failed-logon-evidence-chain.PNG)

Triage: this isolated failure was generated intentionally; it is not evidence of a brute force attack. In a real investigation, compare the account, source, logon type, repeated failures and any subsequent successes before escalating.

## Test 2: file integrity monitoring

Created C:\SIEM-Lab\watch, backed up the agent configuration, and added `<directories realtime="yes">C:\SIEM-Lab\watch</directories>` inside the existing syscheck block  of ossec.conf. After restarting the agent, the dashboard listed the directory. A controlled text file was created and edited; FIM Findings showed created, modified and deleted events for fim-test.txt.  The temporary filename's rename also generated created and deleted findings. The deletion appeared after a later refresh, illustrating indexing delay.

## Evidence

These are genuine lab captures. Selected host and network identifiers were blanked in the event and agent images; cursors were removed from two captures; the FIM image is cropped to the finding fields.

**1. Appliance settings** ![VM settings](01-vm-configuration.png)

**2. Active agent** ![Agent summary](02-agent-active.png)

**3. Windows source event** ![Security 4625](03-windows-4625.png)

**4. Indexed Wazuh event** ![Discover 4625](https://raw.githubusercontent.com/tk-alajmi/wazuh-windows-siem-lab/f8dce78/04-wazuh-4625-event.png)

**5. FIM findings** ![FIM change findings](05-fim-findings.png)

**6. Failed logon finding** ![Wazuh finding](https://raw.githubusercontent.com/tk-alajmi/wazuh-windows-siem-lab/f8dce78/06-wazuh-4625-finding.png)

## Reproduce and extend

Follow the official VM and Windows agent guides, verify downloaded artifacts, isolate the appliance on a host only adapter, and enroll a test endpoint. Create the watch directory before adding it to the agent's syscheck configuration at C:\Program Files (x86)\ossec-agent\ossec.conf; restart the agent. Generate only controlled test activity and compare source timestamps and fields with Discover and FIM Findings.

## Method and validation

1. Import the checksum verified OVA in VirtualBox. Before first boot, configure the VM resources and attach it to a host only network. Boot and complete the appliance's first login setup, then open its local dashboard.
2. Install the signed Windows agent, enroll it with a short lived single use token and start the service. Confirm the endpoint is active in the dashboard. Keep tokens and credentials out of evidence.
3. Generate one controlled failed local logon. Compare Event Viewer Security 4625 with Discover, recording the timestamp, logon type and status. Treat ingestion and alerting as separate validation goals. In Threat Hunting > Findings, inspect the matching finding's event fields.
4. Create the watch folder, back up the agent configuration, add the realtime directory entry and restart the agent. Make controlled file changes and check FIM Findings for each observed action, allowing for indexing delay.

## Limitations and next steps

One endpoint and one appliance were tested. This is not a production SOC. A single 4625 generated a low level finding; repeated failure correlation and outbound notification delivery were not tested. Next: extend the test matrix and document retention and access controls.

## References

- [Wazuh virtual machine deployment](https://documentation.wazuh.com/current/deployment-options/virtual-machine/virtual-machine.html)
- [Wazuh operating system log collection](https://documentation.wazuh.com/current/user-manual/capabilities/log-data-collection/configuring-log-collection/configuration.html)
- [Wazuh file integrity monitoring](https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/index.html)

## Investigation guide
The validation chain has three distinct checkpoints: Windows Event Viewer establishes what the endpoint recorded; Discover shows that corresponding telemetry reached Wazuh; Threat Hunting > Findings shows the resulting low level finding. Matching event code, account context and source time is stronger evidence than relying on a dashboard count alone. A finding is not proof that an outbound notification was delivered or that repeated failures were correlated.
### Read a failed logon
Event 4625 records a failed logon. In this test, logon type 2 denotes an interactive logon; status `0xC000006D` indicates a failed authentication and substatus `0xC0000064` identifies an unknown user. The fictitious account makes this a controlled validation, not evidence of an attack. For triage, compare account, source (when populated), logon type, status, frequency and any later successful 4624 events; normalize time zones before joining records. Preserve the original event and finding fields rather than inferring intent from one failure.
### Interpret file integrity results
The agent's existing `syscheck` block was extended with `<directories realtime="yes">C:\SIEM-Lab\watch</directories>` after the directory was created and the configuration backed up. After an agent restart, a benign file was created and edited; FIM Findings showed created, modified and deleted events. The temporary file rename produced additional create/delete records, and deletion appeared after a later refresh. Check the path, action and time against the test record; a change finding alone does not establish who made it or why.
### Practical verification and troubleshooting
For a repeatable test, record the intended action, endpoint, local and UTC times, and expected result before making a benign change. If the agent is inactive, check its service, enrollment and connectivity to the appliance. If 4625 is missing, first confirm it exists in the Windows Security log, then check collection, agent status, time range and filters in Discover. If FIM results are missing, verify the exact watched path and `syscheck` entry, restart the agent after configuration changes, and allow for indexing and refresh. After testing, restore the backed up configuration and remove only lab test files if the watch is no longer needed.
### Validation matrix
| Checkpoint | Observed result | Evidence |
| --- | --- | --- |
| Appliance | Vendor SHA 512 compared; 4 vCPUs, 8 GiB RAM and host only adapter | [VM settings](01-vm-configuration.png) |
| Agent | Windows agent 002 appeared active | [Agent summary](02-agent-active.png) |
| Failed logon | One 4625 source event, indexed telemetry and a low level finding | [Windows](03-windows-4625.png) · [Discover](04-wazuh-4625-event.png) · [Finding](06-wazuh-4625-finding.png) |
| File integrity | Create, modify and delete findings; extra rename related records and refresh delay | [FIM findings](05-fim-findings.png) |
| Repeated failures and delivery | Not tested in this lab | Planned follow up, not a validated outcome |

### Architecture and boundaries
The Windows 11 machine is both the VirtualBox host and the monitored endpoint. Its Wazuh agent collects configured Windows events and FIM data; the existing host only network connects it to the appliance. The appliance combines manager, indexer and dashboard roles: analysis produces findings, indexed records support search, and the dashboard presents them for review. This compact topology is useful for learning and correlation, but one endpoint and one appliance do not establish production scale, availability, retention, access controls or network hardening.
### Next experiments (planned)
Future work: define a bounded repeated failure scenario with a benign single failure control; measure source to index delay across several trials; validate a notification end to end separately from the finding; and document retention, access and backup choices. Record expected versus observed results and sanitized evidence for each test. These are proposals, not claims about the current lab.


## Lab walkthrough: from deployment to evidence

The goal was to establish a small, observable path from a Windows endpoint to a Wazuh appliance and then follow two controlled activities through that path. The checkpoints below separate setup, collection and interpretation so that a reader can tell what each piece of evidence actually proves.

### 1. Prepare the appliance and endpoint

The Windows 11 machine was both the VirtualBox host and the monitored endpoint. The official Wazuh 5.0.0 OVA was checked against the vendor SHA-512 value before import. Before first boot, the appliance was configured with 4 vCPUs, 8 GiB RAM, VMSVGA, a UTC hardware clock and the existing host-only adapter. The dashboard was accessed locally; this is a lab, not a production network design.

The signed Windows MSI was installed and a short-lived, single-use token enrolled the agent. Agent 002 appeared active in the dashboard. Active status is a connectivity checkpoint, not proof that every event or file change is collected. Credentials and private host identifiers are excluded from this repository.

### 2. Trace a failed logon

The controlled local failure used a fictitious account. Event Viewer recorded Security 4625 with interactive logon type 2 and an unknown-user substatus. Discover showed the corresponding event with authentication-failure context. Threat Hunting > Findings showed a low-level finding from the Windows integration with matching event fields and source time.

For a repeatable comparison, record the endpoint, test account, local and UTC time, logon type, status and substatus before searching. Match those fields across the source event, Discover and the finding. A count alone is weaker evidence. If the source exists but the search is empty, check the time range, filters, agent health and collection before drawing a conclusion.

### 3. Trace file integrity changes

The watch directory was created first, then the existing agent configuration was backed up and extended inside its syscheck block. After an agent restart, the dashboard listed the directory. A benign file was created, edited and deleted; FIM Findings displayed those actions. The temporary filename rename produced additional create/delete records, and deletion appeared after a later refresh.

When repeating the test, record the path and time of each separate action and compare them to the finding's path, action and timestamp. Refresh after allowing for indexing. A finding shows a change to a monitored object, not who made it or why; use endpoint context and an authorized change record before treating it as suspicious.

### Example triage note

**Observation:** One intentionally generated local failed logon produced a Windows 4625 record, an indexed Wazuh event and a low-level finding. **Assessment:** This is a controlled validation, not evidence of compromise or brute force. **Disposition:** Document the matched evidence as a successful single-event test; repeated-failure correlation and notification delivery remain untested.

For an unexpected failure, the next investigation would compare account and source context, frequency, other failures and any subsequent successful 4624 events. Normalize timestamps and preserve original records. Escalation depends on the surrounding evidence and local procedures, not on this lab's single finding alone.

### Troubleshooting by checkpoint

If the source event is absent, check the intended endpoint, the Windows Security log and audit settings first. If it exists but Discover is empty, check agent service, enrollment, connectivity, collection, time range and filters; allow for indexing. If the event is indexed but no finding appears, inspect the integration and finding view separately. For missing FIM results, verify the watched path and syscheck entry, restart the agent after a configuration change, and refresh.

  ### Reusable test record

  For each new scenario, document the objective; endpoint and software versions; authorized action; path or account; local and UTC times; expected source, indexed event and finding; actual result; evidence link; and any mismatch. Mark each checkpoint as observed, not observed or not tested. This prevents a successful collection test from being confused with a successful alert-delivery test.
## Investigation: controlled failed logon

This case follows one low-level Windows integration finding back to its source. The lab deliberately attempted a local sign-in with the fictitious account `SIEMLabInvalid` on 26 December 2026. It is a validation case, not a production incident.

### 1. Start with the finding

In Threat Hunting > Findings, the Windows integration produced a low-level finding linked to the failed sign-in. Its linked fields included event code `4625` and action `authentication-failure` at the source time. The finding is evidence of detection of this event, not evidence that repeated failures were correlated or that a notification was delivered.

![Wazuh failed-logon finding](06-wazuh-4625-finding.png)

### 2. Check the indexed event

In Discover, the `wazuh-events-v5*` data source showed the matching Security event with code `4625`, action `authentication-failure`, dataset `security`, and error code `0xc0000064`. Its displayed time was 26 December 2026 at 09:14:09.993 local. Matching the event fields and time ties the finding to the source more strongly than a count alone.

![Indexed Windows event in Wazuh](04-wazuh-4625-event.png)

### 3. Corroborate on the endpoint

In Event Viewer, Windows Logs > Security was filtered for `4625`. The selected Audit Failure was logged at 09:14:06 local. It recorded interactive logon type `2`, status `0xC000006D` and substatus `0xC0000064` for the fictitious account. The source network address was `::1` with port `0`, and the authentication package was `Negotiate`. The loopback address supports a local origin; it is not a remote attacker address.

![Windows Security 4625](03-windows-4625.png)

![Source network and authentication context](09-4625-network.png)

### 4. Final analysis

The source record, indexed event and finding describe the controlled local failure. The unknown-user substatus is consistent with the fictitious test account, and the loopback source and interactive logon fit the test. This is expected lab activity, not proof of compromise or brute force. A single failure also cannot rule out other activity.

For an unexpected finding, preserve the original record and compare the account, source, frequency, surrounding failures and subsequent successful `4624` events in a normalized time window. Escalation depends on that context and local procedures. Repeated-failure correlation and outbound notification delivery were not tested here.
