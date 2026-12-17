# Charlotte HQ test record

**Lab observations · December 14, 2026** · [Repeat the checks](../../documentation/charlotte-hq/README.md) · [Next tests](../../ROADMAP.md)

These entries summarize recorded lab observations. Raw Charlotte terminal captures and sanitized configuration excerpts have yet to be attached. The tables describe the observed runs. They do not attest to the current running configuration.

## Campus routing

The team needed to locate the first forwarding decision for an HR request. The access switch carried the department VLAN to the core. The core provided the gateway and selected the SRX for external destinations.

| Check | Recorded observation | What the team learned |
| --- | --- | --- |
| HR client to gateway | `10.10.30.10` received 5/5 replies from `10.10.30.1` | The HR client could reach its local gateway during the test. |
| Core forwarding | Default next hop `10.255.0.2`. The lookup for `203.0.113.10` used `ge-0/0/0.0`. | The tested destination leaves the core toward the SRX. |
| SRX and HQ edge | Default next hops `10.255.0.6` and `10.255.0.10`, respectively | The edge and provider are separate troubleshooting points. |
| Server to local gateway | `203.0.113.10` received 5/5 replies from `203.0.113.1` | The server had local reachability on its data interface. |

**Still open** · Verify the IT and Accounting endpoints. Record a permitted cross-VLAN test, its core route and a trace or capture showing the path taken. The perimeter tests cannot establish department isolation.

## Session direction

An employee needs replies to outbound traffic. A server initiating a fresh request is a separate policy decision. Both directions below use the **Charlotte** build. The older two-router lab is the architectural comparison only.

| Test | Initiator → destination | Echo replies | SRX observation |
| --- | --- | ---: | --- |
| HR outbound | `10.10.30.10` → `203.0.113.10` | 5/5 | Three valid sessions observed under `default-permit/5` |
| New inbound request | `203.0.113.10` → `10.10.30.10` | 0/5 | No matching sessions observed during the check |
| Inbound after the ICMP exception | Same source and destination | 5/5 | Three valid sessions matched `ALLOW-EXT-TO-HR-ICMP/6`, entering `ge-0/0/0.0` and leaving `ge-0/0/1.0` |

The ping counts and session samples are separate observations. The positive policy match identifies the rule used for the successful inbound test. A missing session alone cannot identify the cause of a drop. The broad outbound permit also leaves least-privilege application access unproven.

**Still open** · Confirm the lab exception is inactive, repeat the negative test with a matching policy counter or log, then retest HR outbound. Preserve all three results with timestamps.

## Server return path

A working management connection could hide a routing problem. The team asked Ubuntu which interface it would use to reach `10.10.20.10` and added a specific campus route.

| Observation | Selected path |
| --- | --- |
| Before | Management default through `ens4` |
| After adding the campus route | `10.10.0.0/16` via `203.0.113.1` on `ens3`, source `203.0.113.10` |
| After applying Netplan | The lookup still selected `ens3` and the same data next hop |

For the return prefix, the ISP selected `10.255.0.9`, the HQ edge selected `10.255.0.5` and the SRX selected `10.255.0.1`. This let the team check the reply path before opening additional access. A post-reboot check is pending.

**Accounting remains inconclusive** · The server received 0/3 replies from `10.10.20.10`. Verify the client, its gateway and an outbound control test before interpreting this result. The route lookup alone cannot prove delivery.

## Adding a new result

Keep the original observation and append a dated follow-up. Use the [evidence checklist](../../ROADMAP.md#record-a-milestone) to link sanitized evidence, the test procedure and any unresolved issue. Store application, VPN and automation results separately as each becomes available.

[Campus walkthrough](../../demo/campus-security.md) · [Hybrid walkthrough](../../demo/hybrid-cloud.md)
