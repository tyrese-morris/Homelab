# Home Lab — Interactive Map & Documentation

A Windows Server 2022 lab I built from scratch, documented as an interactive map. Every
piece of it explains not just what I set up, but why I set it up that way.

[**View the live map →**](https://tyrese-morris.github.io/Homelab/)

---

## The environment

|Layer|Build|
|-|-|
|**Physical network**|Dedicated lab segment behind its own router · TP-Link TL-SG108E 8-port managed switch|
|**Virtualization**|VMware Workstation Pro — Type 2 hypervisor|
|**Domain controller**|Windows Server 2022 Standard · AD DS, DNS, DHCP, Group Policy|
|**Domain client**|Windows 11 Enterprise joined to `lab.local`|
|**Firewall**|pfSense CE on FreeBSD — WAN/LAN interfaces, stateful rules, NAT|
|**Analysis**|Wireshark — ICMP, DNS and DHCP packet captures|

**Certifications:** CompTIA A+ · CompTIA Network+ (N10-009) · Microsoft AZ-900 ·
CompTIA Security+ (SY0-701)

I didn't study for Network+ and then build this. Building it *was* how I studied, and
I'd configured and broken most of the exam material before I ever saw a practice question.

---

## VLAN segmentation — 802.1Q on a managed switch

Four VLANs on real hardware: default, management, lab, and an isolated guest segment.
Port 1 is a tagged trunk carrying all VLANs to the router; ports 2–4 are untagged access
ports, one per VLAN.

![802.1Q VLAN configuration showing four VLANs with tagged and untagged port members](images/vlan-802.1q-table.png)

PVIDs decide which VLAN an untagged frame lands in when it enters an access port — the
setting behind most "this port can't reach the network" problems.

![PVID assignments per switch port](images/vlan-pvid-assignments.png)

**What this demonstrates:** Layer 2 segmentation, 802.1Q tagging, trunk vs access port
roles, PVID assignment, and the fact that VLANs cannot route between themselves without
a Layer 3 device.

---

## pfSense firewall — stateful filtering and NAT

pfSense CE running as a VM with two interfaces: WAN facing the untrusted side, LAN
serving the lab. A firewall needs two sides or it has nothing to separate.

![pfSense LAN interface configured static with a DHCP range](images/pfsense-lan-config.png)

Once it was up, both interfaces came online at gigabit — WAN pulling an address from the
untrusted side, LAN acting as the gateway for everything in the lab.

![pfSense dashboard showing system information and both interfaces up](images/pfsense-dashboard.png)

**What this demonstrates:** stateful vs stateless inspection, top-down rule processing
where first match wins, outbound NAT, RFC 1918 addressing, and firewall log analysis.

### Rebuilt — separating the firewall from identity

The first build had pfSense running DHCP and DNS for the lab. That's reasonable for a home
network and wrong for an Active Directory environment, and **three of the four pfSense
entries in the troubleshooting log below trace back to that single decision**: clients handed
the firewall's address for DNS and unable to find the domain, a DHCP pool overlapping the
domain controller's static address, and two DHCP servers answering on the same wire.

The deeper problem was that it made the firewall a dependency of authentication. When
pfSense misbehaved, the domain went with it.

The rebuild separates the two:

```
Internet
   │
pfSense WAN ── NAT network
pfSense LAN ── 192.168.1.1 ── host-only network
                                  │
                                  ├─ domain controller (static)
                                  │    ├── DNS  — authoritative for lab.local
                                  │    └── DHCP — scope clear of the static range
                                  │
                                  └─ Windows 11 client (DHCP from the DC)
```

**The firewall routes and filters. The domain controller owns the services Active Directory
depends on.** The DC and client now sit on the same segment and talk directly, so switching
the firewall off costs internet access and nothing else — which is the property the first
build never had, and the one that let a firewall problem block unrelated labs.

---

## Packet analysis — Wireshark

**The full DHCP DORA handshake** captured by releasing and renewing a lease. Discover and
Request come from 0.0.0.0 to the broadcast address — the client has no IP yet and doesn't
know where the server is. All four packets share one Transaction ID, which is what ties
the conversation together across broadcasts.

![Wireshark capture of DHCP Discover, Offer, Request and Acknowledge sharing a transaction ID](images/wireshark-dhcp-dora.png)

**ICMP echo request and reply.** Requests leave with TTL 128, the Windows default; replies
return at 114. Every router hop decrements it by one, so the gap is a built-in hop counter
— the same mechanism traceroute is built on.

![Wireshark ICMP capture showing echo requests at TTL 128 and replies at TTL 114](images/wireshark-icmp-ttl.png)

**DNS queries and responses**, with the router acting as a forwarder — and a steady stream
of background lookups from applications nobody was actively using.

![Wireshark DNS capture showing queries and responses through the local forwarder](images/wireshark-dns-query.png)

**What this demonstrates:** reading the OSI model in live traffic, display filters, the
DHCP lease process, TTL and hop counting, DNS resolution and forwarding.

---

## Active Directory & Group Policy

Windows Server 2022 promoted to domain controller: AD DS with an integrated DNS zone,
a DHCP scope authorized in the directory, organizational units, and Group Policy objects
targeted at specific OUs.

### Building the domain

**Before the role goes on:** static IP assigned, server renamed to its final name, DNS
pointing at itself. Renaming a server is trivial; renaming a domain controller afterward
is not, so the name has to be right first.

**Installing AD DS** adds the role and the management tools — ADUC, GPMC, the
ActiveDirectory PowerShell module — and nothing else. The role sits completely inert.
There is no domain and nothing can authenticate against the server yet.

**Promotion** is the step that creates it, launched from the warning flag in Server
Manager. The decisions it asks for:

| Screen | Choice | Why |
| --- | --- | --- |
| Deployment configuration | Add a new forest · `lab.local` | A new forest builds a directory from nothing; the other options join one that exists |
| DC options | DNS checked, Global Catalog forced on | The first DC in a forest *must* be a GC, and RODC needs a writable DC to exist first |
| DSRM password | Set, and stored separately | Directory Services Restore Mode is offline recovery — you need it when the directory itself is what's broken |
| DNS delegation warning | Pass | A delegation points a parent zone at this one; `lab.local` has no parent |
| NetBIOS name | `LAB` | The short form behind "Sign in to: LAB" and the `LAB\username` prefix |
| Paths | `C:\Windows\NTDS` · `C:\Windows\SYSVOL` | Two different things: the directory database queried over LDAP, and a file share that delivers Group Policy over SMB |

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "lab.local" -DomainNetbiosName "LAB" -InstallDNS

# verify
Get-ADDomain; Get-ADForest; Get-ADDomainController
```

**DNS** installs with the promotion and builds the `lab.local` zone, AD-integrated so it
replicates with the directory rather than living in a text file. Two things the promotion
does *not* do, and both are easy to miss: **forwarders** are unconfigured, which is where
external resolution belongs — the DC answers for `lab.local` from its own zone and hands
everything else upstream. And no **reverse lookup zone** is created, so `nslookup` against
an IP returns nothing until you add one.

```
nslookup -type=SRV _ldap._tcp.dc._msdcs.lab.local    # the record a domain join looks for
nltest /dsgetdc:lab.local                            # which DC the client found, and how
```

**DHCP** needs the static IP in place first — the role installs without one but throws a
validation warning, because a DHCP server that can't be found at a constant address is a
contradiction. After install, the post-deployment wizard **authorizes the server in Active
Directory**: the DC keeps a list of authorized DHCP servers, and a domain-joined Windows
DHCP server checks that list on startup and refuses to serve leases if it isn't on it.
That's the built-in defense against a rogue DHCP server — which in practice means somebody
plugging a consumer router into a wall jack.

Scope design is the part worth planning. Low addresses stay out of the pool and are
reserved for infrastructure; the pool starts above them. A static address sitting inside a
DHCP range is a duplicate-IP conflict waiting to be handed out. Then the options, which is
where most DHCP problems actually live:

| Option | Value | Note |
| --- | --- | --- |
| 003 Router | the gateway | |
| 006 DNS Servers | **the domain controller** | Not the router, not a public resolver — this is the one that broke my first domain join |
| 015 DNS Domain Name | `lab.local` | |

Precedence runs most-specific-wins: **reservation → scope → server**.

The OUs started flat at the domain root, shown below, and were later nested under a parent
OU so policy could flow through three levels instead of two. The icons are worth noticing —
you can link a GPO to an OU you created, but not to a built-in container like Users or
Computers.

![Active Directory Users and Computers showing the lab.local tree with four organizational units](images/ad-ou-structure.png)

Inside an OU with its test user. This is the level a Group Policy object gets linked at,
and where a real account would live.

![An organizational unit containing a user object](images/ad-ou-user.png)

**What this demonstrates:** domain services, the AD/DNS dependency, DHCP scope design that
keeps static infrastructure clear of the dynamic pool, OU hierarchy, and GPO scoping.

### Group Policy

Beyond making a single setting apply: how policies resolve when several touch the same
thing, and how to prove which one won.

**Blocking removable storage**, linked at the domain — the first policy here built for a
security reason rather than to watch Group Policy work. A USB stick is the simplest
exfiltration path there is, and in healthcare PHI on a lost thumb drive is a reportable
breach, so this is close to a mandatory control.

```
Computer Configuration → Policies → Administrative Templates → System
  → Removable Storage Access → All Removable Storage classes: Deny all access
```

Worth knowing what it does and doesn't do: this blocks **access**, not installation. The
device still installs and appears in Device Manager — the user just can't read or write to
it. Stopping the driver loading at all is **Device Installation Restrictions**, a separate
control, and real deployments often use both.

Policies process **Local → Site → Domain → OU**, parent OU before child, and the last one
processed overwrites the rest — so the GPO closest to the object wins. Within a single
container, link order 1 has the *highest* precedence, because the list is processed in
reverse. To make that visible I built three GPOs at three levels, each setting a wallpaper
labeled with where it was linked, so the desktop itself names the winner.

Two tools do the proving. `gpresult /r` reports what applied and, just as useful, what
didn't and why — and its output has two independent halves, one for the computer and one
for the user. `gpresult /h` writes a full HTML report attributing every setting to the GPO
that supplied it. **Group Policy Modeling** in GPMC simulates the result for any
user/computer pair without applying anything, which answers "what breaks if I move this
user to that OU" before you move them.

![Desktop Wallpaper group policy setting configured with a UNC path](images/gpo-wallpaper-policy.png)

The policy references the image by UNC path rather than a local one, so it resolves from
any machine in the domain instead of only the server holding the folder.

![A domain-joined client desktop showing the wallpaper enforced by Group Policy](images/gpo-wallpaper-applied.png)

Landing on a domain client. Labeling each wallpaper with the level it was linked at means
the desktop itself reports which GPO won — the precedence result becomes readable at a
glance instead of something you dig out of a report.

**What this demonstrates:** GPO precedence and inheritance, link order, User vs Computer
configuration, UNC-based policy paths, and RSoP diagnostics.

### Delegated administration

A Helpdesk group granted password-reset rights over a single OU, and nothing else anywhere
— tested with an ordinary account holding no administrative rights of its own.

The alternative is putting technicians in Domain Admins, at which point everyone who
answers the phone can delete the domain. Delegation keeps the blast radius inside one OU
and the number of people with full domain control small.

Underneath, the wizard writes an **ACE onto the OU's access control list** — the same
permission model as NTFS, applied to directory objects instead of files. On the Security
tab the granted right shows only as *Special permissions*, ticked and greyed, because it's
too granular for the simple view; Advanced shows `Reset password`, applying to descendant
user objects.

**There is no undelegate wizard.** Removing one means deleting the entry from that Advanced
view by hand, which is why delegations accumulate in real environments — easy to grant,
invisible unless you look, and rarely audited. *"Who has rights on this OU?"* is an access
review question, and that tab is where the answer lives.

### The domain client

![Windows sign-in screen showing "Sign in to: LAB"](images/domain-join-signin.png)

A Windows 11 client joined to `lab.local`. The "Sign in to: LAB" line is the confirmation
— it only appears once a machine is domain-joined. The password prompt is the account's
must-change-at-next-logon flag, the same mechanism behind every helpdesk password reset.

---

## IIS — hosting an internal site

Internet Information Services installed as a role and serving an internal site at its own
hostname, over HTTP and then HTTPS. IIS sits underneath a lot of things that aren't
obviously websites — intranet portals, line-of-business apps, Exchange's web services,
SharePoint on-prem, and the management console of a great deal of vendor software.

**A binding is three values that must be unique together: IP, port, and host name.** The
host name is the interesting one — it's how a single server with one IP hosts many sites on
one port. The browser sends the name it asked for in a `Host` header and IIS routes on it.

HTTPS can't do that unaided: the server has to choose a certificate *before* anything can be
decrypted, so it can't read the header yet. **SNI** resolves it by sending the hostname in
the clear during the TLS handshake. Before SNI, every certificate needed its own IP address.

**A hostname binding needs a matching DNS record**, and that record has to be created by
hand — the client machines in this lab have A records nobody typed, because domain-joined
machines register themselves through dynamic updates. A service name has no machine behind
it to do that. Machines announce themselves; services get published by an administrator.

**Application pools** are the isolated worker process each site runs in, so one site
crashing doesn't take the others with it. Each pool runs as an identity, and that identity —
not the person browsing — is what needs permission when a site reaches a file share or a
database.

Every certificate warning reduces to three checks:

| Check | Fails when |
| --- | --- |
| Issued by an authority the client trusts | self-signed, or an internal CA the client doesn't have |
| Name on the certificate matches the name typed | browsing by a name it wasn't issued for |
| Inside its validity dates | expired |

Knowing *which* of the three is failing is most of what troubleshooting TLS consists of.

---

## Patch management — a live vulnerability, end to end

All three Windows Server 2022 machines patched against **NemesIIS (CVE-2026-142748)**, an
ASP.NET flaw that lets one web request run code on an IIS server with no login. It was being
actively exploited at the time.

The order was inventory, snapshot, pilot, patch, restart, verify:

- **Inventory** showed the servers were not equally exposed. LAB-CM01 had IIS and ASP.NET,
  LAB-DC01 had IIS, and LAB-FS01 had neither.
- **Pilot** was LAB-FS01, because it had the least to lose. The other two followed.
- **Verify** caught a problem. Windows Update said *You're up to date* while LAB-FS01 was on
  build 20348.5622 and still missing KB5143584. Checking again found it, and the build moved
  to 20348.6019.

![Windows Server build 20348.6019 on LAB-FS01](images/patch-build-6019.png)

**The green tick is not evidence. The build number is.**

---

## Configuration Manager (SCCM) — in progress

Patching three servers by hand works. Patching three hundred does not. **LAB-CM01** runs
Configuration Manager 2509 with SQL Server 2022, so updates can be deployed to groups of
machines and reported on from one place.

- **Working:** the primary site, management point, distribution point, WSUS, and the software
  update point. The first update sync has been started.
- **Next:** choose products, install the client, and deploy the first update.

Setup said it had finished twice while the site was broken. The cause was a SQL driver version
that Microsoft lists as incompatible with this release. The full trail is in the
troubleshooting log.

![Configuration Manager services running on LAB-CM01](images/mcm-services-running.png)

---

## Azure zero trust — in progress

A segmented Azure network where being inside does not mean being trusted. Management and
servers sit in separate subnets, and no machine has a public IP address.

- **The problem:** Azure's default `AllowVnetInBound` rule lets everything in a virtual
  network reach everything else, on every port.
- **The fix:** allow RDP from the management subnet at priority 100, then deny the rest of the
  virtual network at priority 4000.
- **The test:** from the management VM, port 3389 connected and port 445 did not. The server's
  own firewall could also explain the 445 result, so confirming which rule blocked it is next.
- **The storage:** one storage account, HTTPS only, no anonymous access, and reachable only from
  the management subnet. Opening it from outside the network returned an access error.

---

## Troubleshooting log

Real failures, root causes, and fixes. I keep this because a build that breaks teaches
you more than one that doesn't.

**Two DHCP servers on one segment.** After standing up pfSense, the domain controller came
up on a subnet pfSense doesn't even own, with no default gateway — and the firewall GUI was
unreachable. VMware runs its own DHCP service on host-only networks, so two servers were
answering and the hypervisor won the race. This is rogue DHCP in miniature; the real-world
version is someone plugging a consumer router into an office wall jack.

![Domain controller holding an address from the wrong subnet with no gateway, and the pfSense GUI failing to load](images/dhcp-conflict-wrong-subnet.png)

**What a DHCP failure looks like from the client side.** A 169.254 address, a 255.255.0.0
mask, and an empty default gateway. The blank gateway is the giveaway — nothing answered
the broadcast.

![ipconfig output showing an APIPA address and blank default gateway](images/apipa-dhcp-failure.png)

**A new client that could ping the DC but not find the domain.** Zero packet loss to the
domain controller, and `nslookup lab.local` returned nothing. pfSense was handing out its
own address as the DNS server — but a domain join hunts for a family of service records
that Active Directory creates in its own zone when a DC is promoted, and a firewall holds
none of them.

![DNS Manager showing the _msdcs, _sites, _tcp and _udp service record folders in the lab.local zone](images/ad-dns-service-records.png)

The successful ping is what isolated it: connectivity was fine, so the fault had to be
name resolution. I fixed it at the source rather than on the one machine — in pfSense's
DHCP options, so every future client gets it automatically.

![pfSense DHCP server LAN options with the DNS server field set to the domain controller](images/pfsense-dhcp-dns-option.png)

![nslookup resolving lab.local against the domain controller](images/dns-resolution-fixed.png)

**A GPO that reached nobody.** Correctly built, correctly linked, and `gpresult` reported
`Applied Group Policy Objects: N/A`. The distinguished name explained it —
`CN=Administrator,CN=Users`. Users is a container, not an OU, and you can't link a GPO to
a container, so an OU-linked policy can never reach an account living there.

![gpresult user settings section showing CN=Administrator,CN=Users with no applied group policy objects](images/gpresult-no-user-policy.png)

|Problem|Root cause|
|-|-|
|Configuration Manager setup finished, but the management point returned 404 and the console could not connect|ODBC driver 18.7.1.1, a version Microsoft lists as a known problem with Configuration Manager 2603 and earlier, blocked the connection to SQL. Replaced with 18.6.2.1|
|ABE enabled and NTFS correct, but the folder still listed|ABE was on the child share while the client connected through the parent — the setting belongs to the share you come in through|
|A folder stayed visible after that was fixed|The built-in `Users` group was still on its ACL, and on a domain-joined machine that group contains Domain Users|
|DHCP service running and scope Active, but no client ever leased|Scope built on `194.168.1.0` instead of `192.168.1.0` — it never matched the server's own interface|
|Firewall installer halted: "cannot reach the Netgate servers"|A net-installer on a VM with one adapter, on an isolated host-only network|
|`ipconfig /release` returned "no adapter is in the state permissible"|The adapter was statically configured; there was no lease to release|
|Workstation lost internet after VLAN config|Port moved to a VLAN the router didn't route — segmentation working exactly as designed|
|VM pulled an address from the wrong range, no gateway|Two DHCP servers on one segment; the hypervisor's own service answered first|
|New client couldn't locate the domain|DNS pointed at the firewall, which holds none of AD's service records|
|Drive mapping returned "network name cannot be found"|Folder had NTFS permissions but was never actually shared|
|Client couldn't see the domain at all|VM adapter on the wrong virtual network — IP was in a different subnet entirely|
|GPO applied to nothing|Test account lived in a container, not an OU|
|GPO applied to nothing, second time|Policy was created but never linked to anything|
|Group Policy wallpaper rendered solid black|PNG isn't a supported format for that policy — and Group Policy never validates the path|
|Switch management page unreachable|Router and switch shipped with the same default IP|
|DHCP role install threw a validation warning|A DHCP server needs a static address before it can serve leases|

---

## Why this exists

Every node in the map answers three questions: what it is, why it's built that way, and
how it was set up or fixed. Certifications show you studied. A lab you can walk someone
through shows you understood it.

## Running it locally

No build step, no dependencies — a single self-contained HTML file.

```bash
git clone https://github.com/tyrese-morris/Homelab.git
cd homelab
open index.html    # or just double-click it
```

## Tech

Plain HTML, CSS, and vanilla JavaScript. The map layout and connector lines are
generated at runtime from a single data structure, so adding a new lab means adding one
object — no markup changes.

