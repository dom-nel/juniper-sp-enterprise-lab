# Pilot milestones and acceptance tests

[Campus demonstration](demo/campus-security.md) · [Hybrid demonstration](demo/hybrid-cloud.md) · [Engineering records](documentation/README.md)

**Status as of December 16, 2026.** Implemented describes a built capability. Observed describes the specific result recorded in the lab. Open checks need evidence. Planned items describe future work and expected results.

## What the team can show now

| Capability | Status | Evidence | Remaining question |
| --- | --- | --- | --- |
| Charlotte access, core and routed server path | Implemented · HR tested | [Gateway and next-hop observations](validation-outputs/charlotte-hq/README.md#campus-routing) | Can IT and Accounting reach their gateways and approved destinations? |
| Ubuntu return routing | Implemented · lookup repeated after Netplan | [Management versus data interface](validation-outputs/charlotte-hq/README.md#server-return-path) | Does the route persist after a reboot? |
| SRX stateful policy | Implemented · directional ICMP tests observed | [Baseline and exception](validation-outputs/charlotte-hq/README.md#session-direction) | Is the test permit inactive, with a logged negative control and fresh outbound success? |
| Configuration retrieval | Implemented on an earlier router | [PyEZ run and script](automation/junos-pyez/README.md) | Can the team safely repeat collection on the new lab devices? |

## Campus acceptance

**Open checks.** An unreachable workstation can look like a firewall denial. Verify the IP, VLAN, MAC learning and gateway for each client. Test one approved local pair and compare the core lookup and capture with external traffic. Recheck the inbound HR policy after restoring the baseline. Record a matching deny event and a successful outbound control.

These checks help support distinguish a host issue from a policy decision. [Repeat the procedures](documentation/charlotte-hq/README.md) and attach sanitized excerpts to the [current record](validation-outputs/charlotte-hq/README.md).

**Planned supporting work.** For repeatable client setup, test DHCP on a pilot VLAN and record the lease, gateway and resolver. For a separate internet-egress test, document the need for source NAT, the original and translated addresses and a successful reply. Keep this separate from the routed campus and private VPN tests so the original source remains traceable.

## Inventory service

**Planned · Charlotte first.** Staff need an accurate answer during a call. Host a small read-only page on the Ubuntu test server using Nginx. Compare an HTTP request with HTTPS in an isolated lab and settle on HTTPS for the employee workflow.

- Configure the test name `inventory.lab.test` and a certificate trusted by the test client. Use a browser-capable client on an approved VLAN.
- Request `https://inventory.lab.test/items/P-104`. Confirm a valid certificate, HTTP 200 and the expected sample content **P-104 · 18 available**. Record a matching Nginx request and SRX session.
- From an independently working client outside the approved group, verify that access fails for the intended reason. Retain the policy evidence.
- Use a filtered Wireshark view to explain HTTP visibility and the HTTPS handshake. Publish only a sanitized excerpt.

**Evidence to add** · Client result, relevant server log, matched policy, negative control and packet analysis. Keep the same item and quantity when moving the page so the application owner can compare results.

## Private AWS pilot

**Planned · Charlotte to AWS.** Keep the inventory server private while allowing approved HQ users to reach it. Establish a real upstream path for the lab VPN endpoint. The simulated provider network alone cannot reach AWS. Place the service on a private EC2 instance and connect the HQ SRX to an AWS virtual private gateway using site-to-site IPsec and BGP.

**Evidence to add** · First verify the page inside the VPC. Record tunnel and peer state, the learned application route, the AWS route back to the pilot subnet and the permitted application flow. Repeat the trusted HTTPS lookup from HQ, verify the destination is private and match the request to the server log. These checks determine whether an employee can actually use the cloud service.

## Durham branch

**Planned · after HQ acceptance.** Employees should be able to answer the same question without calling Charlotte. Connect the branch SRX to the HQ hub with a route-based IPsec VPN. Use OSPF for the branch routes and exchange only the intended pilot networks with the AWS path. Check for overlaps with the campus summary.

**Evidence to add** · Record the branch route to the private service, HQ forwarding and policy, and the return route to the branch. Repeat the positive and negative HTTPS tests from Durham. Record the result and elapsed time from the employee’s workstation.

## Repeatable deployment

**Planned · after manual validation.** A second site should inherit an approved configuration with its own addressing. Start with a sanitized backup of the working reference, separate site variables from shared Ansible templates and use Python to validate the same employee lookup.

**Evidence to add** · Reviewed changes, first run, a second unchanged run with zero configuration changes, the item and quantity check, a controlled failure that the check catches and a tested recovery. Measure deployment time and manual corrections before claiming savings.

## Pilot decision

Before starting, agree on the pilot group, comparison period and thresholds with the customer. Measure median time to answer a stock question, the share of lookups requiring an HQ call and correct answers out of attempted lookups. Review unexpected access separately. Baseline, target and pilot values are pending. Expand only after the service owner reviews the evidence and outstanding exceptions.

## Record a milestone

Use a dated entry under `validation-outputs/<milestone>/`. Retain prior results, including failures. Copy this outline into the record for each engineering session.

```markdown
### YYYY-MM-DD · Test name

- Customer problem and intended outcome
- Design decision and implementation change
- Environment, device versions, starting state and prerequisites
- Source, destination, protocol, procedure and expected result
- Observed result, timestamp, status and links to sanitized evidence
- Negative control, cleanup and retest
- Business impact, remaining uncertainty and next decision
```

Link the record from the relevant lab guide and update this status page. Update the overview, affected diagram and both walkthroughs in the same change when the customer claim changes. Replace a planned screen with the measured result. Keep detailed commands in the engineering guide so each talk stays within ten minutes.

Keep credentials, keys, raw device backups, private management details and unreviewed captures out of the public repository.
