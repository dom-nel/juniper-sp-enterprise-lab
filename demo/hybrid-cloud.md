# Can the branch answer a stock question in one call?

**Hybrid cloud · 10 minutes** &nbsp; · &nbsp; [Overview](../README.md) · [Presenter guide](README.md)

## 0:00–1:00 · What does the employee need?

> A customer wants 12 access points. What does the Durham team do today when it cannot see Charlotte’s inventory?

**Proposed pilot.** Test the same read-only lookup in Charlotte and in the cloud. An authorized employee should see **P-104 · 18 available** over HTTPS. That sample answer would let the employee confirm availability during the call. Record today’s lookup time and calls to headquarters for comparison.

## 1:00–3:00 · Can the service reply to the right network?

**Tested in Charlotte.** A healthy server can still send replies out the wrong interface. The team kept administration separate and added a specific return route for campus traffic. The [Ubuntu lookup changed from the management link to the data link](../validation-outputs/charlotte-hq/README.md#server-return-path).

In a separate test, HR received [five replies from the external server](../validation-outputs/charlotte-hq/README.md#session-direction). These observations help the team isolate network faults before moving the application. HTTPS and cloud access remain untested.

## 3:00–4:30 · How will we recognize a working application?

**Planned in Charlotte.** Serve sample stock data on Nginx first. A web server can respond successfully while returning the wrong page. Check the certificate, response status, item and quantity together. Match the request to the server log and SRX session.

Keeping the [same acceptance test](../ROADMAP.md#inventory-service) through migration gives the application owner a direct comparison of the employee experience.

## 4:30–7:00 · How will Durham reach private inventory?

**Proposed design.** Keep the inventory server on a private AWS subnet. First connect Charlotte to AWS over a site-to-site IPsec VPN. Then add Durham through Charlotte so both offices can use the same private service.

![Proposed path from Durham through Charlotte to private inventory in AWS. Both VPN links and the cloud service are planned.](../topology/hybrid-inventory-plan.svg)

Check the route to the application and the return route to the client. Repeat the lookup from each office and match it to the server log. A working tunnel alone leaves the employee’s question unanswered. [Cloud and branch acceptance tests](../ROADMAP.md#private-aws-pilot) cover both directions.

## 7:00–9:00 · Can we repeat the rollout?

**Existing backup · deployment planned.** Manual changes at every site make differences hard to spot. In an earlier lab, a [Python and PyEZ script](../automation/junos-pyez/pull_config.py) retrieved the committed router configuration. The [run record](../automation/junos-pyez/README.md) documents that read-only step.

After the manual pilot passes, Ansible will apply shared settings with site-specific values. A Python check will repeat the stock lookup. A second run with identical inputs should change nothing. The lookup should still return the same item and quantity. This gives the next site a repeatable acceptance test.

## 9:00–10:00 · Would the pilot justify expansion?

**Decision requested.** Start with one approved team. Compare its lookup time and calls to headquarters against the baseline. Review failed lookups, confirm an unapproved client cannot retrieve stock and agree on a threshold before adding another office.

> If the pilot works technically but staff still call Charlotte, what would we need to change?

[Campus security walkthrough](campus-security.md) · [Milestones](../ROADMAP.md) · [Overview](../README.md)
