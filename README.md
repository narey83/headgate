<div align="center">
  <img src="assets/headgate-banner.png" width="100%" alt="HeadGate — Multi-tenant firewall orchestration. Central policy. Local enforcement.">
  <p>
    <a href="#architecture">Architecture</a> &nbsp;·&nbsp;
    <a href="#a-firewall-change-in-practice">How a change works</a> &nbsp;·&nbsp;
    <a href="#console-tour">Console tour</a> &nbsp;·&nbsp;
    <a href="#project-status">Project status</a>
  </p>
  <p>
    <a href="#project-status"><img src="https://img.shields.io/badge/status-pre--alpha-orange" alt="Status · pre-alpha"></a>
    <img src="https://img.shields.io/badge/Go-control%20plane-00ADD8?logo=go&amp;logoColor=white" alt="Go control plane">
    <img src="https://img.shields.io/badge/React-console-149ECA?logo=react&amp;logoColor=white" alt="React console">
    <img src="https://img.shields.io/badge/PostgreSQL-storage-4169E1?logo=postgresql&amp;logoColor=white" alt="PostgreSQL storage">
    <img src="https://img.shields.io/badge/Linux-nftables-22253D?logo=linux&amp;logoColor=white" alt="Linux and nftables">
    <img src="https://img.shields.io/badge/FRRouting-BGP%20%2B%20OSPFv2-7652C5" alt="FRRouting lab · BGP and OSPFv2">
  </p>
</div>

# HeadGate

**Manage multiple customers’ firewalls from one console. Keep each customer’s traffic separate.**

HeadGate is a firewall management platform for network teams and service providers. Operators use the web console, CLI or API to decide who can change a policy, review its history and restore an earlier version. **EdgeGate** is the appliance that filters and routes the traffic.

Imagine two customers sharing a pair of appliances. Northstar wants to change outbound access at its London office. Cedar Labs needs its branch policy to stay exactly as it is. HeadGate lets an authorised operator target the London firewall, and EdgeGate checks that change locally before it takes effect.

## Architecture

<img src="assets/architecture.png" width="100%" alt="Operators send policy to HeadGate, which stores revisions in PostgreSQL and exchanges desired and observed state with EdgeGate over mutual TLS. Northstar and Cedar Labs traffic crosses separate virtual firewalls on the active EdgeGate.">

**Follow the violet arrows for management.** A Customer Domain groups a customer’s permissions, quotas and audit history. The HeadGate lab appliance includes PostgreSQL as a local service for policy revisions and audit history. EdgeGate authenticates over mutual TLS, fetches the revision and reports what it observes.

**Follow the teal arrows for traffic.** Each customer can own several virtual firewalls, called Edge Domains. Each has its own Linux network namespace, routing table, connection tracking and nftables rules. Customer packets never pass through HeadGate.

The HA cluster has exactly two members, active and standby. It needs no third voting host. If management goes offline, EdgeGate continues enforcing the last confirmed policy. If the active appliance fails, the standby can take over once the old active member has been isolated. This step, called *fencing*, prevents both appliances from taking control at once.

## A firewall change in practice

| Step | What happens at Northstar |
| :--- | :--- |
| **1 · Select** | The operator opens Northstar and selects London HQ. HeadGate checks their permissions for that customer. |
| **2 · Save** | HeadGate validates the policy and records a revision and audit event. If another operator has already changed that firewall, the stale submission is rejected. |
| **3 · Apply** | EdgeGate checks the revision locally, records the previous state and starts a rollback timer before changing the firewall rules. |
| **4 · Confirm or restore** | A confirmed change becomes the new baseline. If confirmation never arrives, EdgeGate restores the previous rules locally. |

**How do you know the change reached the firewall?** HeadGate tracks three states separately. *Desired* is the revision an operator requested. *Applied* is the revision the appliance installed. *Observed* is what the appliance read back. A successful save establishes the desired state. The other two require evidence from EdgeGate.

## Console tour

These screenshots show the development interface with fictional customers and simulated events. The management screens use sample API responses. The policy and trace screens are static prototypes with fixed examples.

### Customer Domains

Select a customer to see their limits, recent changes and virtual firewalls. Here Northstar has separate Edge Domains for its headquarters, branch and public services.

[![HeadGate Customer Domains with Northstar selected and its three virtual firewalls listed](assets/customer-domains.png)](assets/customer-domains.png)

### Authentication audit

Review sign-ins, failed attempts and rejected sessions. Filter by actor, outcome, time range or request ID to follow an individual event.

[![HeadGate authentication audit showing synthetic sign-ins, failures and session events](assets/audit.png)](assets/audit.png)

### From policy to packet

The **Policies** prototype shows where the configured HTTPS rule sits in the evaluation order. **Packet Trace** follows a sample TCP connection to port 443 and shows which rule accepted it. Both views use the same example.

<table>
  <tr>
    <td width="50%" valign="top"><a href="assets/policies.png"><img src="assets/policies.png" width="100%" alt="Policies prototype with built-in rules and an Allow LAN HTTPS rule"></a></td>
    <td width="50%" valign="top"><a href="assets/packet-trace.png"><img src="assets/packet-trace.png" width="100%" alt="Packet Trace prototype showing the matching HTTPS rule and accept verdict"></a></td>
  </tr>
</table>

## Project status

**Pre-alpha · 26 December 2026** &nbsp;·&nbsp; **Routing protocols are qualified separately.**

**What happens to an unfinished report during failover?** In the lab, the original appliance accepted a signed report but stopped before publishing the outcome. Its successor verified the replicated report and completed the record. The rebuilt standby checked that the signed report matched the original.

| Area | What we’ve verified |
| :--- | :--- |
| **Management** | Operators can submit firewall and routing revisions from the web console and CLI, inspect audit history and select an earlier firewall revision. |
| **Firewall & failover** | Two virtual appliances delivered and restored firewall rules. Separate failover tests kept established TCP and UDP connections alive during takeover. |
| **Dynamic routing** | Real FRRouting processes exchanged IPv4 routes using eBGP and OSPFv2. Tests checked client traffic, rollback and isolation between customers with overlapping networks. |
| **BGP validation** | A patched FRRouting lab build checked configuration offline and used TCP-AO on a candidate kernel. Production BGP remains disabled. |
| **Operator review** | The web console and CLI let administrators approve the exact firewall and routing revisions together. The history distinguishes an accepted signature from confirmation by both helpers. |
| **Recovery** | Local traffic continued through a controller replacement. In a separate test, the surviving appliance restored forwarding under its own identity after a service interruption. |
| **Credentials** | Appliances rejected replayed key deliveries. After certificate renewal, services rejected the old certificates even after a restart. |

**Firewall Failover · 23 December 2026** — One of three signed KVM trials using an independent supervisor SSD passed. All 48 connections survived four transfers in that run. Two attempts stopped before failover.

**Installer lab results · 18 December 2026** — All three roles installed and booted through graphical and serial setup in isolated virtual machines. First access still depends on fixed lab networking and a separate browser helper. Earlier firmware stalls remain under review.

**WAN lab results · 16 December 2026** — Nine signed appliance boots passed 324 translated exchanges and 144 expected timeouts across 27 monitor stalls. Ordinary recovery still worked after the single delayed retry was spent.

**Earlier lab results · 15 December 2026** &nbsp;·&nbsp; The deployment and failover run with a simulated TPM passed **46/46** checks. The earlier routing run passed **134/134** checks across **14** scenarios. All **12** PostgreSQL suites and **53** frontend tests passed. The Go race detector covered **41** tested packages.

**Next up** — Review routing readiness for newly enrolled clusters and protect reservations against adapter conflicts. Standby admission failures under load remain open. VRRP and CARP remain planned. Physical power-loss tests remain deferred.

### Recent updates

- **2026-12-26 · Client Checks on Every VLAN** — Clients on eight tagged networks passed 24 KVM checks across the original appliance, encrypted replacement and cold restart. Each received its reserved IPv4 address and IPv6 prefix. Local DNS answered on both protocols and refused names outside the configured zones.
- **2026-12-26 · Eight Networks Restored** — A replacement Home / Lab appliance in KVM recovered eight named VLANs from an encrypted backup. All eight returned the expected DNS answers before backup, after recovery and after a cold restart. Office and Workshop clients also verified DHCP leases and IPv6 address discovery.
- **2026-12-26 · A Separate LAN for Workshop** — On a signed Home / Lab appliance in KVM, Workshop used LAN 2 while Office stayed on LAN. The firewall rejected untagged and incorrectly tagged traffic on LAN 2. Automatic rollback restored access, and both networks worked after restart. In a separate handback test, North and South reported Ridge again after fresh customer approval.
- **2026-12-26 · Customer Routing Tables** — A Northwind administrator approved Ridge separately for North and South. Both signed EdgeGate appliances prepared empty routing tables and reported success on the dashboard in KVM. Closing setup removed eligibility. This test did not enable customer forwarding.
- **2026-12-26 · Controlled Table Setup** — Platform administrators can open a five-minute window to prepare empty routing tables on a verified pair. Customer approval is still required. In KVM, changing owners suspended setup twice and the dashboard allowed both windows to be closed. Forwarding stayed unchanged.
- **2026-12-26 · Routing Table Approval** — Installed HeadGate now checks for matching reports from both appliances before approving or delivering customer routing tables. Administrators can still revoke delivery while agreement is missing. Four signed KVM transfers verified the shared check. Full customer delivery on a newly enrolled pair remains open.

---

<div align="center">
  <img src="assets/headgate.svg" width="52" alt="HeadGate logo">
  <p><strong>HeadGate</strong> &nbsp;·&nbsp; <a href="assets/headgate.svg">Vector logo</a> &nbsp;·&nbsp; <a href="assets/headgate.png">PNG logo</a> &nbsp;·&nbsp; <a href="assets/headgate-banner.png">Banner</a></p>
  <p>This public showcase contains the project overview and artwork. The source code is maintained privately.</p>
</div>
