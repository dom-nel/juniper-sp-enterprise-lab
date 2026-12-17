# Who can start a connection?

**Charlotte HQ · 10 minutes** &nbsp; · &nbsp; [Overview](../README.md) · [Presenter guide](README.md)

## 0:00–1:00 · What changed at headquarters?

> When an employee contacts a service, should that service also be able to start a new conversation with the employee?

The [earlier lab](../documentation/static-routing/README.md) routed two VLANs through one router. Its route entries showed where traffic should go. The path had no dedicated firewall to demonstrate who could initiate a session. Charlotte moved the gateways to a Layer 3 switch and placed a Juniper SRX at the perimeter so operations can answer both questions.

![Earlier router gateways compared with the Charlotte core and firewall. All three test results belong to Charlotte.](../topology/charlotte-before-after.svg)

## 1:00–3:00 · Which traffic stays on campus?

**Implemented · local path test pending.** A department should be able to reach approved local resources without a trip to the perimeter. The core gives each VLAN a gateway called an integrated routing and bridging interface, or IRB.

Follow HR on the [Charlotte map](../topology/charlotte-hq.svg). The core has a local interface for Accounting on VLAN 20. Its route toward the external Ubuntu server leads to the SRX. This gives support a place to start when only one destination fails.

[Recorded route checks](../validation-outputs/charlotte-hq/README.md#campus-routing) cover HR and the external path. A permitted cross-department test still needs a trace. Any department-to-department restrictions need enforcement on that local path.

## 3:00–6:00 · What happens when the server goes first?

**Tested in the lab.** A reply to an employee and a new request from the server have different access requirements. We tested both directions, then added an inbound ICMP exception for the lab.

| Who sent the first ping? | Replies | What the SRX showed |
| --- | ---: | --- |
| HR contacted the server | **5 of 5** | Outbound sessions matched the existing permit |
| Server contacted HR | **0 of 5** | No matching session appeared during the check |
| Server retried after the exception | **5 of 5** | Three observed sessions matched the named exception |

[Inspect the policy evidence](../validation-outputs/charlotte-hq/README.md#session-direction). A timeout alone cannot establish why a packet was lost. The policy match after the change gives the team a specific rule to review. The employee workflow does not require this lab exception. Confirm its removal and repeat the baseline before sign-off.

## 6:00–8:00 · Could the return route explain a failure?

**Corrected in the lab.** The server had one link for administration and another for application traffic. Its initial lookup for an Accounting host selected the management link. A more specific campus route sent replies toward the simulated provider instead.

[Compare the two route lookups](../validation-outputs/charlotte-hq/README.md#server-return-path). The change gave operations a way to check the return path before broadening firewall access. Accounting still needs an independent connectivity test.

## 8:00–10:00 · What should we approve next?

**Planned pilot.** Employees need stock information. The next test will put a read-only inventory page on Nginx and permit an approved client to reach it over HTTPS. A successful lookup must show **P-104 · 18 available**, with a matching server log and firewall session. A second, working client outside the approved group must produce a documented denial.

This would let the service owner approve one business transaction with clear access limits. [Review the pilot criteria](../ROADMAP.md#inventory-service).

> Which team should pilot the lookup, and who should remain outside the access group?

[Hybrid cloud walkthrough](hybrid-cloud.md) · [Engineering guide](../documentation/charlotte-hq/README.md) · [Overview](../README.md)
