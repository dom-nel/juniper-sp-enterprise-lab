# Charlotte HQ lab guide

[Campus walkthrough](../../demo/campus-security.md) · [Hybrid walkthrough](../../demo/hybrid-cloud.md) · [Observed results](../../validation-outputs/charlotte-hq/README.md)

Use this guide to reconstruct the reference path and repeat its checks in an isolated lab. It documents the design and the observed routing decisions. A sanitized Charlotte EVE-NG export and full configuration set are pending. The earlier four-node lab export belongs to a separate build.

## Reference topology

![Charlotte departmental VLANs, three transit subnets, an external test server and separate management connections](../../topology/charlotte-hq.svg)

The test asks whether staff can contact an external host while the network team retains control over new inbound requests. Use EVE-NG with a Layer 2 access switch, a Junos Layer 3 core, a vSRX, two Junos routers, three test clients and an Ubuntu server with two interfaces. The ISP and external segment are simulated. Use a Linux client for browser and HTTPS tests.

### Access and gateways

The table records the campus assignments used for the design. Only the HR host has a documented successful client-to-gateway test in this build.

| Client | HQ-ACC-01 port | VLAN | Client address | Gateway on HQ-CORE-01 |
| --- | --- | ---: | --- | --- |
| HR | `ge-0/0/1` | 30 | `10.10.30.10/24` | `irb.30` · `10.10.30.1` |
| Accounting | `ge-0/0/2` | 20 | `10.10.20.10/24` | `irb.20` · `10.10.20.1` |
| IT | `ge-0/0/3` | 10 | `10.10.10.10/24` | `irb.10` · `10.10.10.1` |

Use untagged access ports. Carry VLANs 10, 20 and 30 tagged across the 802.1Q trunk from `HQ-ACC-01 ge-0/0/0` to `HQ-CORE-01 ge-0/0/1`. Associate each VLAN with its IRB. If two departments require isolation, identify the enforcement point on the path between them. Local routing at this core bypasses the perimeter SRX.

### Routed links

Addresses are listed in endpoint order. Keep administrative traffic separate on `fxp0` and the server’s `ens4`.

| First endpoint | Second endpoint | First IP | Second IP | Prefix |
| --- | --- | --- | --- | --- |
| HQ-CORE-01 `ge-0/0/0` | HQ-FW-01 `ge-0/0/1` | `10.255.0.1` | `10.255.0.2` | /30 |
| HQ-FW-01 `ge-0/0/0` | HQ-RTR-01 `ge-0/0/0` | `10.255.0.5` | `10.255.0.6` | /30 |
| HQ-RTR-01 `ge-0/0/1` | ISP-RTR-01 `ge-0/0/1` | `10.255.0.9` | `10.255.0.10` | /30 |
| ISP-RTR-01 `ge-0/0/0` | EXT-SRV-01 `ens3` | `203.0.113.1` | `203.0.113.10` | /24 |

## Reconstruct the routing baseline

To keep failures attributable to one change, verify each adjacent pair before testing the full path. The next hops below reproduce the recorded routing design.

| Node | Route toward the server | Route toward campus |
| --- | --- | --- |
| HQ-CORE-01 | Default via `10.255.0.2` | Direct department /24s on the IRBs |
| HQ-FW-01 | Default via `10.255.0.6` | `10.10.0.0/16` via `10.255.0.1` |
| HQ-RTR-01 | Default via `10.255.0.10` | `10.10.0.0/16` via `10.255.0.5` |
| ISP-RTR-01 | Direct `203.0.113.0/24` | `10.10.0.0/16` via `10.255.0.9` |
| EXT-SRV-01 | Local on `ens3` | `10.10.0.0/16` via `203.0.113.1` on `ens3` |

Use the listed /24 networks for host tests. The summary route also covers unused addresses. Traffic for an unused subnet could loop between the core default and the SRX summary. Check for that condition before expanding the plan. Review overlaps and more-specific routes before adding a branch.

## Compare local and external traffic

For a client that can reach its gateway, the next question is whether the destination should use the SRX. On the core, inspect the gateway interfaces, the local subnet and the external forwarding decision.

```text
show interfaces terse | match irb
show route 10.10.20.0/24 exact
show route 0.0.0.0/0 exact
show route forwarding-table destination 203.0.113.10
```

Look for the Accounting subnet on `irb.20` and the external path toward the SRX on `ge-0/0/0.0`. Verify both clients independently. For an approved local pair, collect a successful test, a trace and a matching capture on the campus link. Compare with the perimeter path for the external host. Save a timestamp and the filter used. Missing packets on one capture alone are inconclusive.

## Return path

To detect replies leaving through management, run these checks on EXT-SRV-01. Use the data interface for the server gateway test.

```bash
ip -br addr show ens3
ip route get 10.10.20.10
ip route get 10.10.30.10
ping -I ens3 -c 5 203.0.113.1
```

The intended next hop for both campus destinations is `203.0.113.1` on `ens3`. The [recorded correction](../../validation-outputs/charlotte-hq/README.md#server-return-path) covers the Accounting lookup. Check for a more specific route before changing the management default.

## Repeat the firewall test

The objective is to distinguish a reply from a fresh inbound request. Use the core-facing interface in the inside zone and the edge-facing interface in the outside zone. Keep the source addresses intact for this routed baseline. Verify the active policy order and record the starting state before testing.

1. **Control.** From the HR client, ping `10.10.30.1`, then `203.0.113.10`. Record five attempts each. Sample the SRX while the traffic is active. The original lab matched `default-permit`. For a fresh isolated reproduction, a scoped HR-to-server ICMP permit suffices.
2. **Reverse direction.** With no inbound exception active, start a fresh test from Ubuntu using `ping -I ens3 -c 5 10.10.30.10`. Compare the result with session state and a matching deny counter or log. Keep source, destination and routing fixed.
3. **Controlled exception.** For a separate lab repeat, restrict the outside-to-inside test permit to ICMP from `203.0.113.10/32` to `10.10.30.10/32`. Repeat the same server command and identify the matched rule. For a presentation, use the [recorded policy comparison](../../validation-outputs/charlotte-hq/README.md#session-direction) without changing the live configuration.
4. **Restore and retest.** Remove or deactivate the test permit, verify the baseline configuration and allow existing test sessions to expire. Repeat both directions with new traffic. Save the policy evidence and outcome. This final check remains open in the original lab.

On the SRX, collect only relevant excerpts while each test runs.

```text
show security policies
show security flow session source-prefix 10.10.30.10/32 destination-prefix 203.0.113.10/32
show security flow session source-prefix 203.0.113.10/32 destination-prefix 10.10.30.10/32
```

A session sample identifies direction, interfaces and matched policy. A separate negative control and a deny record support a blocking claim. Use the [milestone checklist](../../ROADMAP.md#record-a-milestone) before updating a customer walkthrough.
