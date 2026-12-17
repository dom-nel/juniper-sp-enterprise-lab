# Presenting the proof of concept

Choose one 10-minute walkthrough. Both start with the same Charlotte lab. The audience names describe the technical emphasis of these independent demonstrations. The customer is fictional.

- **HPE Juniper focus** · [Campus routing and security](campus-security.md) follows an HR request through the core and SRX. The decision is whether to pilot controlled application access.
- **IBM hybrid cloud focus** · [Hybrid cloud and automation](hybrid-cloud.md) follows a proposed inventory lookup. The decision is whether to test private access from Charlotte before opening Durham. AWS is the proposed hosting environment.

## Before sharing the screen

Open the walkthrough, [test record](../validation-outputs/charlotte-hq/README.md) and the relevant diagram in separate tabs. Keep any lab consoles already signed in and clear of credentials. Use the diagrams and observations throughout if the lab is offline. Distinguish a recorded result from a live check.

The times below include the customer’s answers and screen changes. Choose one short live check. Use the [engineering guide](../documentation/charlotte-hq/README.md) for follow-up questions.

## HPE · Campus routing and security

| Clock | Show | Ask or explain |
| --- | --- | --- |
| 0:00–1:00 | [Before and after](../topology/charlotte-before-after.svg) | “Which systems should be allowed to start a conversation with your employees?” Establish why the team needs a policy decision in addition to a route. |
| 1:00–3:00 | [Current campus](../topology/charlotte-hq.svg) or EVE-NG | Trace HR to its gateway. Contrast the local Accounting interface with the external next hop. Explain where a departmental restriction would belong. |
| 3:00–6:00 | [Three HR tests](../validation-outputs/charlotte-hq/README.md#session-direction) | Pause after the first result. “We got a reply. What happens if the server sends the first packet?” Show the reverse test and named exception. |
| 6:00–8:00 | [Ubuntu route selection](../validation-outputs/charlotte-hq/README.md#server-return-path) | “Would changing a firewall rule fix a reply leaving on the management interface?” Compare the interface selected before and after the route change. |
| 8:00–10:00 | [Inventory pilot](../ROADMAP.md#inventory-service) | Separate the demonstrated ICMP behavior from the pending HTTPS check. Agree on one permitted and one excluded user group. |

**Optional live check** · Send the HR ping and inspect the corresponding SRX session while traffic is flowing. Keep the recorded inbound comparison on screen for the exception. No policy change is needed during the presentation.

## IBM · Hybrid cloud and automation

| Clock | Show | Ask or explain |
| --- | --- | --- |
| 0:00–1:00 | [Employee scenario](hybrid-cloud.md) | “How long does a stock check take today? When does the branch have to call HQ?” Agree on the task to measure. |
| 1:00–3:00 | [Return route](../validation-outputs/charlotte-hq/README.md#server-return-path) | Show why a healthy server could still fail the customer. Identify the data interface and the route that sends replies back to campus. |
| 3:00–4:30 | [Application test](../ROADMAP.md#inventory-service) | Ask what an HTTP success code would miss. Explain why the actual part and quantity matter. |
| 4:30–7:00 | [Target design](../topology/hybrid-inventory-plan.svg) | Start at Charlotte and follow the proposed private route into AWS and back. Add Durham only after the HQ lookup passes. |
| 7:00–9:00 | [PyEZ source](../automation/junos-pyez/pull_config.py) | Point to the read of the committed configuration. Contrast that completed step with the planned Ansible deployment and Python service check. |
| 9:00–10:00 | [Rollout measures](../ROADMAP.md#pilot-decision) | Agree on a lookup-time target, a limit for calls to HQ and who reviews denied access before expanding. |

**Optional live check** · Run the Ubuntu route lookup from the [lab procedure](../documentation/charlotte-hq/README.md#return-path). Until the service exists, use the acceptance criteria for the inventory and VPN portions. Once validated, replace that explanation with the employee’s lookup and the matching log.

[Return to the project](../README.md)
