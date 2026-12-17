# Engineering records

[Customer overview](../README.md) · [Presentation guide](../demo/README.md) · [Current milestones](../ROADMAP.md)

## Charlotte reference build

Use the [campus lab guide](charlotte-hq/README.md) for wiring, addressing, forwarding decisions and repeatable checks. The [test record](../validation-outputs/charlotte-hq/README.md) separates observed outcomes from untested paths. The [proposed hybrid design](../topology/hybrid-inventory-plan.svg) is the next application architecture.

## Earlier builds and reusable work

These records preserve the decisions and open issues for their own topologies. Device names, VLAN assignments and next hops can differ from Charlotte.

| Engineering question | Reference | Evidence and limits |
| --- | --- | --- |
| Where were the VLAN gateways before the core switch? | [Two-router build](static-routing/README.md) · [EVE-NG image](../topology/two-router-lab-2026-10-27.png) | [Static routes and gateway screenshot](../validation-outputs/static-routing/README.md). A separate 8/26 result remains unresolved. |
| Can the team retrieve a configuration without changing it? | [Python and Junos PyEZ](../automation/junos-pyez/README.md) · [Script](../automation/junos-pyez/pull_config.py) | Read-only NETCONF retrieval on an earlier router. Deployment automation remains planned. |
| How was the original SRX baseline built? | [Four-node lab](phase-1/README.md) · [Diagram](../topology/phase-1-topology.svg) · [Lab export](../topology/Build%20The%20Network.unl) | [Interface, route and change records](../validation-outputs/phase-1/). Traffic acceptance was incomplete in that lab. |
| Why move the early lab host? | [Resource exhaustion](../troubleshooting/local-vsrx-resource-exhaustion.md) · [Google Cloud deployment](phase-1/gcp-eve-ng-deployment.md) | [Host validation](../validation-outputs/phase-1/gcp-host-validation.txt). This was a cloud-hosted lab environment, separate from the proposed AWS application. |

The original [device roles](device-roles.md), [hostname convention](hostname-convention.md), [link map](interface-circuit-map.md), [addressing](ip-addressing-plan.md) and [VLAN proposal](vlan-plan.md) describe earlier designs. Use the [Charlotte assignments](charlotte-hq/README.md#access-and-gateways) for the current walkthrough.

[Previous project overview](https://github.com/dom-nel/juniper-sp-enterprise-lab/blob/164d2716bf74a3ea4168b9ea006b1c06cb7d7d4c/README.md) · [Previous development roadmap](https://github.com/dom-nel/juniper-sp-enterprise-lab/blob/164d2716bf74a3ea4168b9ea006b1c06cb7d7d4c/ROADMAP.md)
