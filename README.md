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

**Follow the violet arrows for management.** A Customer Domain groups a customer’s permissions, quotas and audit history. HeadGate records the desired policy in PostgreSQL. EdgeGate authenticates over mutual TLS, fetches the revision and reports what it observes.

**Follow the teal arrows for traffic.** Each customer can own several virtual firewalls, called Edge Domains. Each has its own Linux network namespace, routing table, connection tracking and nftables rules. Customer packets never pass through HeadGate.

If management goes offline, EdgeGate continues enforcing the last confirmed policy. If the active appliance fails, the standby can take over once the old active member has been isolated. This step, called *fencing*, prevents both appliances from taking control at once.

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

**Pre-alpha · 15 December 2026** &nbsp;·&nbsp; **Production routing is disabled.**

**Who can confirm a combined change?** In the lab, an administrator signs in and a separate process signs a challenge sent over the proposed path. HeadGate checks the administrator’s access again before both helpers accept the reply. If only one change commits, an operator can restore the previous rules and routes at the local console.

| Area | What we’ve verified |
| :--- | :--- |
| **Management** | Operators can submit firewall and routing revisions from the web console and CLI, inspect audit history and select an earlier firewall revision. |
| **Firewall & failover** | Two virtual appliances delivered and restored firewall rules. Separate failover tests kept established TCP and UDP connections alive during takeover. |
| **Dynamic routing** | Real FRRouting processes exchanged IPv4 routes using eBGP and OSPFv2. Tests checked client traffic, rollback and isolation between customers with overlapping networks. |
| **BGP validation** | FRRouting’s offline parser checked generated configuration before activation. Production BGP requires TCP-AO, which the test platform lacks. |
| **Operator review** | The web console and CLI show the same audited decisions. Acknowledgement leaves routing unchanged. A stale assignment blocks verification. |
| **Recovery** | Local traffic continued through a controller replacement. In a separate test, the surviving appliance restored forwarding under its own identity after a service interruption. |
| **Credentials** | Appliances rejected replayed key deliveries. After certificate renewal, services rejected the old certificates even after a restart. |

**Latest lab results · 15 December 2026** &nbsp;·&nbsp; **128/128** checks across **14** routing scenarios passed. All **10** service lifecycle checks, **11** PostgreSQL integration suites and **47** frontend tests passed. The Go race detector completed across **37** tested packages.

**Next up** — Test whether the surviving appliance can safely activate both changes together. The lab currently stages a verified copy after failover. Physical power loss and hardware key protection still need testing.

### Recent updates

- **2026-12-15 · Failover verification** — The surviving appliance staged the same rules and routes once and rejected a late write from the former owner.
- **2026-12-15 · Managed confirmation** — The lab refused a signed reply when the operator lost administrator access. It also blocked a second use of the same approval.
- **2026-12-15 · Console recovery** — After a partial commit, the local console refused a wrong password and a mismatched deployment ID. The restored rules and routes survived another abrupt guest stop.
- **2026-12-15 · Signed confirmation** — Both helpers checked a signed reply over the proposed path. An unrecognised signer triggered rollback.
- **2026-12-15 · Recovery verification** — A fresh process rolled back both pending changes after the coordinator stopped. All 13 routing scenarios used the same verified worker build.
- **2026-12-15 · Combined changes** — A fresh TCP connection verified both firewall and routing changes in the lab. A broken return path restored the previous rules and routes.

---

<div align="center">
  <img src="assets/headgate.svg" width="52" alt="HeadGate logo">
  <p><strong>HeadGate</strong> &nbsp;·&nbsp; <a href="assets/headgate.svg">Vector logo</a> &nbsp;·&nbsp; <a href="assets/headgate.png">PNG logo</a> &nbsp;·&nbsp; <a href="assets/headgate-banner.png">Banner</a></p>
  <p>This public showcase contains the project overview and artwork. The source code is maintained privately.</p>
</div>
