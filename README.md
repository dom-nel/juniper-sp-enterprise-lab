# Charlotte HQ network modernization

> A customer needs 12 wireless access points. Can a Durham employee check stock while the customer is still on the phone, without calling Charlotte?

This independent EVE-NG lab models a company preparing to open a branch. Its first step is to keep local traffic on campus and control which systems can initiate connections across the perimeter.

- **Tested in Charlotte** · HR gateway and server reachability, return routing and a Juniper SRX policy change.
- **Planned** · An inventory page, private AWS connectivity, the Durham branch and automated deployment.

## Choose a 10-minute demonstration

| Customer question | Walkthrough | Evidence and scope |
| --- | --- | --- |
| Can a service reply to an employee without getting permission to initiate a new request? | [Campus routing and security](demo/campus-security.md) | The network upgrade, forwarding decisions and three SRX tests |
| How will we know a branch employee can use the application after migration? | [Hybrid cloud and automation](demo/hybrid-cloud.md) | A corrected return route, a read-only backup script and a proposed cloud acceptance test |

## What changed in Charlotte?

The [two-router lab](documentation/static-routing/README.md) put the VLAN gateways on R1. In Charlotte the core switch handles local routing, while the SRX evaluates sessions crossing the perimeter. Operations can now investigate a route and a firewall decision separately.

![The earlier two-router path and the Charlotte campus. In Charlotte, HR received five replies, the reverse test received none, then received five after an SRX exception.](topology/charlotte-before-after.svg)

[Read the test record](validation-outputs/charlotte-hq/README.md) · [Inspect the campus topology](topology/charlotte-hq.svg) · [Reproduce the checks](documentation/charlotte-hq/README.md)

## When should the pilot expand?

An authorized employee should open the private page over HTTPS and see **P-104 · 18 available**. An unapproved client should be denied for a documented reason. Compare lookup time and calls to headquarters with the current process before expanding to another site.

[Milestones and acceptance tests](ROADMAP.md) · [Presenter guide](demo/README.md) · [Engineering records and earlier builds](documentation/README.md)
