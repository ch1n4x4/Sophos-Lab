# Sophos Next-Gen Firewall (XG/SFOS) Deployment: Virtual Appliance Setup, Layer 7 Web/Application Filtering & Policy Enforcement

![Project Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)
![Environment](https://img.shields.io/badge/Platform-Sophos%20SFOS%2021.5.0%20%7C%20Ubuntu%20%7C%20VirtualBox-blue?style=flat-square)
![Documentation](https://img.shields.io/badge/Docs-Case%20Study-orange?style=flat-square)

> **Executive Summary:** This project documents the end-to-end deployment, network segmentation, and Layer 7 policy enforcement of a **Sophos Next-Generation Firewall (`SFOS 21.5.0 GA-Build171`)** virtual appliance in Oracle VirtualBox. Acting as the default gateway and inline security boundary between an isolated Host-Only LAN segment (`192.168.56.0/24`) hosting an **Ubuntu Desktop** client (`192.168.56.210`) and the Bridged WAN uplink, the firewall was configured with custom Web Filtering (`NO-SOCIAL-NETWORK`) and Deep Packet Inspection Application Control (`BLOCK P2P & SOCIAL NETWORK` across 465 application signatures) bound to a top-priority firewall rule (`NO-P2P&SOCIAL`). Empirical validation confirmed 100% blocking of unauthorized social media and peer-to-peer traffic (`facebook.com`, `twitter.com`) while preserving uninterrupted access to legitimate educational and reference platforms (`wikipedia.org`, `netacad.com`).

| Field | Detail |
| :--- | :--- |
| **Project Title** | Sophos Firewall Virtual Machine (VM) Setup, Policy Configuration and Implementation |
| **Network Security Engineer** | Chinaza Nnamani |
| **Firewall Appliance & Version** | Sophos Firewall `SFOS 21.5.0 GA-Build171` (`VI-21.5.0_GA.VMW-171` \| Model: `SF01V` / `SFVUNL`) |
| **Firewall Hostname & Admin Portal** | `Darknexx` \| `https://192.168.56.200:4444` (Time Zone: `Africa/Lagos`) |
| **LAN Segment (Port A)** | `192.168.56.0/24` — Firewall `PortA`: `192.168.56.200` \| Ubuntu Client: `192.168.56.210` |
| **WAN Interface (Port B)** | Bridged Adapter (`DHCP`) with Masquerading NAT (`#NAT_Default_Network_Policy`) |
| **Date Completed** | November 15–16, 2025 |

---

## Table of Contents
- [Tools Used](#tools-used)
- [Skills Learned](#skills-learned)
- [1. Problem Statement & Objectives](#1-problem-statement--objectives)
- [2. Architecture & Design Overview](#2-architecture--design-overview)
- [3. Technology Stack & Tooling](#3-technology-stack--tooling)
- [4. Full Documentation Index](#4-full-documentation-index)
- [5. Implementation Walkthrough](#5-implementation-walkthrough)
  - [Phase 1: Sophos Firewall Virtual Machine (VM) Setup & Network Preparation](#phase-1-sophos-firewall-virtual-machine-vm-setup--network-preparation)
  - [Phase 2: CLI Console Network Configuration & Web Admin Initialization](#phase-2-cli-console-network-configuration--web-admin-initialization)
  - [Phase 3: Client VM (Ubuntu) Routing & IP Host Definition](#phase-3-client-vm-ubuntu-routing--ip-host-definition)
  - [Phase 4: Policy Configuration (Web & Application Filters)](#phase-4-policy-configuration-web--application-filters)
  - [Phase 5: Firewall Rule Implementation & Traffic Verification](#phase-5-firewall-rule-implementation--traffic-verification)
- [6. Validation, Testing & Proof of Work](#6-validation-testing--proof-of-work)
- [7. Key Challenges & Trade-Offs](#7-key-challenges--trade-offs)
- [8. Future Enhancements](#8-future-enhancements)
- [Author & Contact](#author--contact)

---

## Tools Used

**Network Security & Next-Gen Firewall**  
![Sophos Firewall](https://img.shields.io/badge/Sophos_Firewall_(SFOS_21.5.0)-005A9C?style=for-the-badge&logo=sophos&logoColor=white)
![Web Filtering](https://img.shields.io/badge/Layer_7_Web_&_QUIC_Filtering-0082C8?style=for-the-badge)
![App Control](https://img.shields.io/badge/DPI_Application_Control_(465_Signatures)-844FBA?style=for-the-badge)

**Virtualization, Operating Systems & Networking**  
![VirtualBox](https://img.shields.io/badge/Oracle_VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu_Desktop_(Client_VM)-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Linux Networking](https://img.shields.io/badge/Host--Only_&_Bridged_Routing-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/GNU_Bash_(ping_%7C_ICMP)-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

---

## Skills Learned

**Network Architecture & Firewall Engineering**  
![Skill 1](https://img.shields.io/badge/Next--Gen_Firewall_(NGFW)_Deployment-Architecture-blue?style=flat-square)
![Skill 2](https://img.shields.io/badge/LAN%2FWAN_Interface_Segmentation_&_NAT-Networking-844FBA?style=flat-square)
![Skill 3](https://img.shields.io/badge/Top--Down_Firewall_Rule_Ordering-Policy_Design-orange?style=flat-square)

**Layer 7 Inspection & Traffic Governance**  
![Skill 4](https://img.shields.io/badge/Category--Based_Web_Filtering-Access_Control-critical?style=flat-square)
![Skill 5](https://img.shields.io/badge/P2P_&_Social_Media_App_Blocking-Application_Control-2088FF?style=flat-square)
![Skill 6](https://img.shields.io/badge/QUIC_Protocol_Blocking_&_Traffic_Auditing-SecOps-success?style=flat-square)

---

## 1. Problem Statement & Objectives

### Background & Risk / Bottleneck
Traditional Layer 3/4 packet-filtering firewalls inspect only IP addresses and TCP/UDP port numbers (`80`, `443`), leaving enterprise networks blind to high-risk application traffic and unproductive web browsing tunneled over standard HTTPS and QUIC connections. In corporate environments, unrestricted **Peer-to-Peer (P2P)** file-sharing applications (such as BitTorrent, LimeWire, and MediaGet) introduce severe malware, botnet, spyware, and bandwidth-exhaustion risks, while unmonitored **Social Networking** platforms degrade workforce productivity and create data exfiltration vectors.

Furthermore, if a newly created restrictive firewall policy is placed below a broad `#Default_Network_Policy` (`LAN -> WAN Any -> Accept`) in the firewall rule table, the firewall's top-down sequential evaluation engine will match the permissive rule first and bypass the security controls entirely.

### Core Objectives
* **Objective 1 (Virtual NGFW Appliance & Segregated LAN Deployment):** Deploy **Sophos Firewall (`SFOS 21.5.0 GA-Build171`)** as a dual-homed virtual appliance in Oracle VirtualBox, segregating the internal `Host-Only` LAN segment (`PortA: 192.168.56.200/24`) from the external `Bridged` WAN uplink (`PortB: DHCP`).
* **Objective 2 (Client Gateway Routing & Object Abstraction):** Configure an **Ubuntu Desktop** client (`192.168.56.210/24`) to route all traffic exclusively through the Sophos Firewall LAN gateway (`192.168.56.200`), register an IPv4 Host Object (`Ubuntu`) in the firewall, and verify baseline WAN connectivity (`unicornitems.com` and `google.com`).
* **Objective 3 (Granular Layer 7 Web & Application Policies):** Engineer a custom Web Filter Policy (`NO-SOCIAL-NETWORK`) to block HTTP/HTTPS `Social Networking` categories with logging enabled, alongside a custom Application Filter Policy (`BLOCK P2P & SOCIAL NETWORK`) denying all `465` application signatures across the `P2P` and `Social Networking` categories.
* **Objective 4 (Top-Priority Rule Enforcement & Empirical Verification):** Bind both policies (with `Block QUIC protocol` enabled) to a dedicated IPv4 Firewall Rule (`NO-P2P&SOCIAL`, Rule ID `#5`) positioned at the **Top** of the rule table, and empirically validate that `facebook.com` and `twitter.com` are blocked while `wikipedia.org` and `netacad.com` remain accessible.

> [!IMPORTANT]
> **Scope Note:** This `README.md` is a complete, self-contained network security engineering case study and operational runbook. It consolidates the full virtual appliance setup, CLI/GUI network configuration, Layer 7 policy definitions, rule ordering logic, and empirical browser/ICMP validation proofs in one file.

---

## 2. Architecture & Design Overview

### System Workflow & Traffic Inspection Topology (Mermaid Diagram)

```mermaid
graph LR
    subgraph HostOnly_LAN ["Segregated LAN Zone (VirtualBox Host-Only Network: 192.168.56.0/24)"]
        HOST["💻 Host Management Interface<br/>IP: 192.168.56.1/24<br/>Accesses Web Admin (:4444)"]
        UBUNTU["🖥️ Ubuntu Client VM<br/>IP Host Object: 'Ubuntu'<br/>IP: 192.168.56.210/24<br/>MAC: 08:00:27:3F:76:E1<br/>Gateway: 192.168.56.200<br/>DNS: 8.8.8.8"]
    end

    subgraph Sophos_NGFW ["Sophos Firewall VM: 'Darknexx' (SFOS 21.5.0 GA-Build171 | 1 Core, 4GB RAM)"]
        PORTA["🔌 PortA (LAN Interface)<br/>Adapter 1: Host-Only<br/>IP: 192.168.56.200/24<br/>MAC: 08:00:27:AE:67:AA"]

        subgraph Rule_Engine ["Top-Down Firewall Rule Evaluation"]
            RULE5{"🔥 Top Rule #5: NO-P2P&SOCIAL<br/>Source: LAN (Ubuntu 192.168.56.210)<br/>Dest: WAN (Any) | Services: Any<br/>Base Action: Accept + Log Traffic<br/>QUIC Protocol: Blocked"}
            WEBPOL["🌐 Web Policy:<br/>NO-SOCIAL-NETWORK<br/>Category: Social Networking -> BLOCK"]
            APPPOL["🛡️ App Control Policy:<br/>BLOCK P2P & SOCIAL NETWORK<br/>465 P2P & Social Apps -> DENY"]
            DEF_RULE["Rule #2: #Default_Network_Policy<br/>(Evaluated Only If Rule #5 Doesn't Match)"]

            RULE5 --> WEBPOL
            RULE5 --> APPPOL
        end

        PORTB["🌍 PortB (WAN Interface)<br/>Adapter 2: Bridged Adapter<br/>IP: DHCP | NAT: MASQ"]

        PORTA --> RULE5
        WEBPOL & APPPOL --> PORTB
    end

    subgraph Internet_WAN ["External Internet (WAN Zone)"]
        BLOCKED["❌ Blocked Destinations:<br/>- facebook.com (Social Networking)<br/>- twitter.com (Social Networking)<br/>- P2P / BitTorrent / LimeWire"]
        ALLOWED["✅ Allowed Destinations:<br/>- wikipedia.org (Reference)<br/>- [www.netacad.com](https://www.netacad.com) (Education)<br/>- unicornitems.com & google.com (ICMP)"]
    end

    HOST -.->|"HTTPS Web Admin<br/>[https://192.168.56.200:4444](https://192.168.56.200:4444)"| PORTA
    UBUNTU ==>|"All Outbound Traffic"| PORTA
    PORTB -.->|"Connection Reset / Blocked"| BLOCKED
    PORTB ==>|"Permitted & NAT Masqueraded"| ALLOWED
```

### Key Design Decisions
1. **Dual-NIC Virtual Appliance Segmentation (`Host-Only` LAN + `Bridged` WAN):** Attaching `Adapter 1` (`PortA`) to a dedicated VirtualBox Host-Only network (`192.168.56.0/24`) and `Adapter 2` (`PortB`) to the physical Bridged Adapter forces the Ubuntu client (`192.168.56.210`) into a physically and logically isolated LAN enclave. The Ubuntu VM has zero direct route to the physical router; every packet must traverse the Sophos Firewall (`192.168.56.200`) for inspection.
2. **Top-Down Rule Ordering (`Rule Position: Top`):** Sophos Firewall evaluates firewall rules sequentially from top to bottom and stops at the first matching rule. Positioning `NO-P2P&SOCIAL` (Rule `#5`) at the **Top** of the rule table—above `#Default_Network_Policy` (Rule `#2`)—ensures traffic from the `Ubuntu` host object is intercepted and subjected to strict Web and Application filtering before hitting the default permissive LAN-to-WAN rule.
3. **Defense-in-Depth Layer 7 Filtering (Web Category + DPI App Signatures + QUIC Block):** Relying on URL categories alone can fail when desktop P2P clients or social media APIs use non-standard ports or QUIC (`UDP 443`) encryption. Combining the `NO-SOCIAL-NETWORK` Web Policy, the `BLOCK P2P & SOCIAL NETWORK` Application Filter (`465` signatures), and **`Block QUIC protocol`** forces browsers to fall back to standard TLS/HTTPS where SNI and Deep Packet Inspection (DPI) can accurately classify and drop prohibited traffic.

---

## 3. Technology Stack & Tooling

### Network & Virtual Appliance Inventory

| Component / Node | Identifier / Name | Interface / Adapter Type | IPv4 Configuration | Role in Architecture |
| :--- | :--- | :--- | :--- | :--- |
| **VirtualBox Host-Only NIC** | `VirtualBox Host-Only Ethernet Adapter` | Virtual Host Interface | `192.168.56.1/24` (`255.255.255.0`) | Provides isolated Layer 2/3 LAN segment between Host, Firewall, and Ubuntu VM |
| **Sophos Firewall VM** | `Virtual_SF` (Hostname: `Darknexx`) | 1 vCPU, 4096 MB RAM, 32 GB + 80 GB VMDKs | Web Console: `https://192.168.56.200:4444` | Next-Generation Firewall (`SFOS 21.5.0 GA-Build171`) inspecting all LAN-to-WAN traffic |
| **Firewall LAN Port** | `PortA` (`Adapter 1`) | `PCnet-FAST III (Am79C973)` — Host-Only (`080027AE67AA`) | `192.168.56.200/24` (DHCP Disabled) | Default Gateway for the internal LAN zone |
| **Firewall WAN Port** | `PortB` (`Adapter 2`) | `PCnet-FAST III` — Bridged (`Intel Wireless-AC 8260`) | `DHCP` (Source NAT `MASQ` enabled) | External WAN uplink to the internet |
| **Ubuntu Client VM** | `Ubuntu` (Firewall IP Host Object: `Ubuntu`) | `Intel PRO/1000 MT Desktop` — Host-Only (`0800273F76E1`) | `192.168.56.210/24` \| GW: `192.168.56.200` \| DNS: `8.8.8.8` | Protected LAN workstation used to test Web, App, and ICMP policies |

### Configured Security Policies & Firewall Rules

| Policy / Rule Type | Name | Target Scope / Categories | Action & Enforcement Details |
| :--- | :--- | :--- | :--- |
| **IP Host Object** | `Ubuntu` | `IPv4 Host` -> `192.168.56.210` | Binds firewall rules specifically to the Ubuntu workstation |
| **Web Filter Policy** | `NO-SOCIAL-NETWORK` | Users: `Anybody` \| Category: `Social Networking` | **Action: `Block`** (HTTP & HTTPS) \| `Enable logging and reporting: ON` |
| **Application Filter Policy** | `BLOCK P2P & SOCIAL NETWORK` | Categories: `P2P` + `Social Networking` (`465` matched apps) | **Action: `Deny`** \| Schedule: `All the Time` \| Template: `Allow All` |
| **IPv4 Firewall Rule (`#5`)** | `NO-P2P&SOCIAL` | Position: **`Top`** \| `LAN (Ubuntu)` -> `WAN (Any)` \| Services: `Any` | Base Action: `Accept` + `Log firewall traffic` + `Block QUIC` + Web & App Filters |

---

## 4. Full Documentation Index

All architectural specifications, step-by-step console/web configurations, and validation screenshots are consolidated directly within this `README.md`:

```text
sophos-firewall-vm-setup-and-policy-implementation/
├── assets/
│   └── images/                      # 26 step-by-step VirtualBox, Sophos CLI/GUI, and Ubuntu verification screenshots
├── Sophos Assessment.pdf            # Original 23-page Project Documentation PDF
└── README.md                        # Complete Self-Contained Engineering Case Study & Runbook
```

| Section Link | Description |
| :--- | :--- |
| [**Phase 1: VM Setup & Host-Only Network**](#phase-1-sophos-firewall-virtual-machine-vm-setup--network-preparation) | Steps 1–5: Unzipping `VI-21.5.0_GA.VMW-171`, importing `.ovf`, configuring `192.168.56.1/24` Host-Only network, and firstboot login. |
| [**Phase 2: Console & Web Admin Setup**](#phase-2-cli-console-network-configuration--web-admin-initialization) | Steps 6–7: Assigning `192.168.56.200` to `PortA` via CLI and completing the initial Web Admin Wizard (`Darknexx`) on port `4444`. |
| [**Phase 3: Client VM & Host Definition**](#phase-3-client-vm-ubuntu-routing--ip-host-definition) | Steps 8–11: Configuring Ubuntu (`192.168.56.210`), creating the `Ubuntu` IP Host object, and verifying gateway routing (`ping google.com`). |
| [**Phase 4: Web & App Filter Policies**](#phase-4-policy-configuration-web--application-filters) | Steps 12–13: Creating `NO-SOCIAL-NETWORK` Web Policy and `BLOCK P2P & SOCIAL NETWORK` Application Filter Policy. |
| [**Phase 5: Rule Binding & Verification**](#phase-5-firewall-rule-implementation--traffic-verification) | Steps 14–19: Creating top-positioned rule `NO-P2P&SOCIAL` and testing blocked (`facebook.com`, `twitter.com`) vs. allowed (`wikipedia.org`, `netacad.com`) sites. |

---

## 5. Implementation Walkthrough

### Phase 1: Sophos Firewall Virtual Machine (VM) Setup & Network Preparation
These initial steps prepare the Sophos Firewall virtual appliance in Oracle VirtualBox and establish the segregated Host-Only LAN environment:

1. **Download and Extract the Sophos Firewall Virtual Appliance:** Downloaded the Sophos Firewall VMware/VirtualBox image archive (`VI-21.5.0_GA.VMW-171`) and extracted the package contents (`sf_virtual.mf`, `sf_virtual.ovf`, `sf_virtual_vm7.ovf`, `sf_virtual_vm8.ovf`, `sf_virtual_vm8_paravirtual.ovf`, `sf_virtual-disk1.vmdk`, `sf_virtual-disk2.vmdk`, and `sf_virtual_virtualbox.ovf`).

2. **Import the Firewall Appliance into VirtualBox:** In Oracle VirtualBox Manager, navigated to **File -> Import Appliance...**, selected **`sf_virtual_virtualbox.ovf`**, and imported the virtual machine (`Virtual_SF`).

3. **Configure the VirtualBox Host-Only Network Adapter:** Opened the VirtualBox **Network Manager -> Host-only Networks**, selected **`VirtualBox Host-Only Ethernet Adapter`**, chose **Configure Adapter Manually**, and set the IPv4 Address to **`192.168.56.1/24`** (Subnet Mask `255.255.255.0`). This creates an isolated virtual LAN segment shared strictly between the host machine, the Sophos Firewall LAN interface, and the Ubuntu client VM.

4. **Attach the Firewall VM to the Host-Only Adapter:** Opened **`Virtual_SF` -> Settings -> Network -> Adapter 1** and attached it to **`Host-only Adapter`** (`VirtualBox Host-Only Ethernet Adapter`, `PCnet-FAST III (Am79C973)`, MAC `080027AE67AA`), binding the firewall's internal LAN interface (`PortA`) to the `192.168.56.0/24` network while keeping `Adapter 2` (`PortB`) on `Bridged Adapter` (`Intel(R) Dual Band Wireless-AC 8260`) for WAN internet access.

5. **Power On the Firewall VM & Authenticate:** Started the **`Virtual_SF`** VM (`Booting '21_5_0_171'`), allowed the appliance firstboot process to initialize (`1 Core`, `4096 MB RAM`, `2 Interfaces`, `32 GB Primary Disk`, `80 GB Auxiliary Disk`), and authenticated at the CLI prompt using the default password **`admin`**.

---

### Phase 2: CLI Console Network Configuration & Web Admin Initialization

6. **Console Network Configuration (`PortA` Static IP Assignment):** From the Sophos Firmware (`SFOS 21.5.0 GA-Build171`, Model `SF01V`) Main Menu, selected **`1. Network Configuration`** -> **`1. Interface Configuration`** and assigned the static IPv4 address **`192.168.56.200/24`** to the internal LAN interface **`PortA`** (keeping `PortB` as default DHCP for WAN). This IP address (`192.168.56.200`) serves as both the management IP and the default gateway for the Ubuntu client VM.


7. **Web Admin Access & Initial Setup Wizard:** From the host browser, navigated to **`https://192.168.56.200:4444`** (the default HTTPS management port) and completed the Sophos Firewall initial setup wizard:
   * **Basic Settings:** Hostname set to **`Darknexx`**, Time zone set to **`Africa/Lagos`**.
   * **Network Settings:** Internet connection set to `DHCP on PortB`; Local network set to `PortA` (`IP: 192.168.56.200/255.255.255.0`, `DHCP disabled`).
   * **Default Network Policy:** Created `#Default_Network_Policy` (`Scan HTTP: Enable`, `Use zero-day protection: Enable`, `Web policy: Default Policy`, `Intrusion prevention: lantowan_general`) and linked NAT rule `#NAT_Default_Network_Policy` (`MASQ`).
   * **Notifications & Backups:** Configured `chinazannamani6060@gmail.com`.
   * Clicked **Finish**, logged in as `admin`, and verified system health in the **Sophos Control Center**.

---

### Phase 3: Client VM (Ubuntu) Routing & IP Host Definition

8. **Configure Client VM Network Adapter:** In Oracle VirtualBox Manager, opened **`Ubuntu - Settings -> Network -> Adapter 1`** and attached it to **`Host-only Adapter`** (`VirtualBox Host-Only Ethernet Adapter`, `Intel PRO/1000 MT Desktop (82540EM)`, `Promiscuous Mode: Allow All`, MAC `0800273F76E1`), placing the Ubuntu client on the same isolated LAN segment as the Sophos Firewall's `PortA` interface.

9. **Configure Client VM Static IP & Gateway Settings:** Inside the Ubuntu VM (`Settings -> Network -> Wired -> IPv4`), selected **`IPv4 Method: Manual`** and configured:
   * **Address:** `192.168.56.210`
   * **Netmask:** `255.255.255.0`
   * **Gateway:** `192.168.56.200` *(Sophos Firewall `PortA` IP)*
   * **DNS:** `8.8.8.8`

10. **Create Firewall IP Host Definition (`Ubuntu`):** In the Sophos Firewall Web Console, navigated to **System -> Hosts and services -> IP host -> Add** and created an IPv4 Host object named **`Ubuntu`** mapped to **`192.168.56.210`** so the client can be explicitly referenced in firewall rules.

11. **Baseline Connectivity Verification:** Verified end-to-end LAN-to-WAN routing and NAT masquerading from the Ubuntu VM through the Sophos Firewall by visiting `http://unicornitems.com` in Firefox and executing `ping google.com -c 5` in the terminal (`5 packets transmitted, 5 received, 0% packet loss`, avg RTT `152.369 ms`).

---

### Phase 4: Policy Configuration (Web & Application Filters)
Before creating the enforcement firewall rule, we engineered two modular Layer 7 inspection policies to block unwanted web categories and high-risk application signatures:

12. **Web Filter Policy (`NO-SOCIAL-NETWORK` — Block Social Networking):**
    * **Policy Creation:** Navigated to **Protect -> Web -> Policies -> Add policy** and created a new Web Policy named **`NO-SOCIAL-NETWORK`** (*"Disable social networking websites"*).
    * **Rule & Activity Configuration:** Clicked **Add rule**, set **Users** to `Anybody`, selected the Web Category **`Social Networking`** under **Activities**, set **Action** to **`Block`** (for both HTTP and HTTPS), and toggled **Status** to **`ON`**.
    * **Logging & Save:** Verified **`Enable logging and reporting`** was checked under **Advanced settings** and clicked **Save**.

13. **Application Filter Policy (`BLOCK P2P & SOCIAL NETWORK`):**
    * **Policy Creation:** Navigated to **Protect -> Applications -> Application filter -> Add** and created a policy named **`BLOCK P2P & SOCIAL NETWORK`** (*"Block all p2p and social networking applications"*, Template: `Allow All`).
    * **Rule Configuration:** Clicked **Add** to define a policy rule, filtered by **Category: `P2P`** and **`Social Networking`**, selected **`Select all`** (matching all **`465`** applications across both categories—including `100BAO P2P`, `Facebook Applications`, `Facebook Commenting`, `Facebook Events`, `Facebook Graph API`, `Facebook Like`, `LimeWire`, `Torrent Clients P2P`, `Twitter Search`, and `LinkedIn`), set **Action** to **`Deny`**, **Schedule** to **`All the Time`**, and saved the policy.

---

### Phase 5: Firewall Rule Implementation & Traffic Verification
The final phase integrated both Layer 7 policies into an active, top-priority firewall rule and empirically verified traffic blocking and allowance from the Ubuntu client:

14. **Create IPv4 Firewall Rule:** Navigated to **Protect -> Rules and policies -> Firewall rules -> Add firewall rule -> New firewall rule**.

15. **General Settings & Top Rule Positioning:**
    * **Rule name:** `NO-P2P&SOCIAL` (*"Don't allow p2p and Social network"*)
    * **Rule status:** `ON`
    * **Rule position:** **`Top`** *(Essential because Sophos Firewall evaluates rules sequentially from top to bottom; placing this rule at the top ensures traffic from `Ubuntu` is inspected by this rule before reaching `#Default_Network_Policy`).*
    * **Action:** `Accept` *(Allows general internet traffic while delegating category/app blocking to the attached Web and Application filters).*
    * **Logging:** Checked **`Log firewall traffic`**.


16. **Source and Destination Scope:**
    * **Source zones:** `LAN`
    * **Source networks and devices:** `Ubuntu` (`192.168.56.210`)
    * **During scheduled time:** `All the time`
    * **Destination zones:** `WAN`
    * **Destination networks:** `Any`
    * **Services:** `Any`

17. **Attach Web & Application Filters (Steps 17–18):**
    * **Web Filtering:** Under **Security features -> Web filtering**, selected **`NO-SOCIAL-NETWORK`** and checked **`Block QUIC protocol`**.
    * **Application Control:** Under **Other security features -> Identify and control applications (App control)**, selected **`BLOCK P2P & SOCIAL NETWORK`** and clicked **Save**.
    * Confirmed in the **Firewall rules** table that **`NO-P2P&SOCIAL` (Rule `#5`)** sits at Row `1` (the very top of the table) and is actively matching packets (`1.02 MB in, 29.05 KB out`).

18. **Empirical Traffic Verification on the Ubuntu Client (Step 19):**
    * **Blocked Traffic (`facebook.com` & `twitter.com`):** Attempted to access `https://facebook.com` and `https://twitter.com` from Firefox on the Ubuntu VM (`192.168.56.210`). Both connections were immediately intercepted and blocked by the Sophos Firewall (`Did Not Connect: Potential Security Issue`).
    * **Allowed Traffic (`wikipedia.org` & `www.netacad.com`):** Navigated to `https://www.wikipedia.org` and `https://www.netacad.com` (Cisco Networking Academy). Both non-prohibited websites loaded normally with zero disruption, confirming selective Layer 7 policy enforcement.

---

## 6. Validation, Testing & Proof of Work

To verify that the Sophos Firewall deployment and Layer 7 policies satisfied all operational and security objectives, the following tests were executed from the Ubuntu client (`192.168.56.210`):

### Baseline vs. Post-Implementation Results

| Test Scenario / Destination | Protocol / Category | Baseline (Before Rule `#5`) | Post-Implementation (With `NO-P2P&SOCIAL` at Top) | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Test 1: Gateway ICMP Routing (`google.com`)** | `ICMP Echo` (`172.217.18.206`) | Unrouted prior to `PortA` setup | `5 transmitted, 5 received, 0% packet loss` (avg `152.3ms`) | **Passed** |
| **Test 2: Baseline HTTP Store (`unicornitems.com`)** | `HTTP` (`E-Commerce`) | Accessible via `#Default_Network_Policy` | Permitted (Not in blocked Web/App categories) | **Passed** |
| **Test 3: Social Media Access (`facebook.com`)** | `HTTPS` (`Social Networking`) | Allowed by `#Default_Network_Policy` | **Blocked** (`Did Not Connect` — Matched `NO-SOCIAL-NETWORK`) | **Blocked** |
| **Test 4: Social Media Access (`twitter.com`)** | `HTTPS` (`Social Networking`) | Allowed by `#Default_Network_Policy` | **Blocked** (`Did Not Connect` — Matched `NO-SOCIAL-NETWORK`) | **Blocked** |
| **Test 5: Reference Portal (`wikipedia.org`)** | `HTTPS` (`Reference / Education`) | Allowed | **Allowed** (Loads normally; selective filtering verified) | **Passed** |
| **Test 6: Learning Portal (`www.netacad.com`)** | `HTTPS` (`Education / IT`) | Allowed | **Allowed** (Loads normally; `1.02 MB` traffic logged on Rule `#5`) | **Passed** |

---

## 7. Key Challenges & Trade-Offs

> [!NOTE]
> Documenting operational roadblocks and how they were resolved during NGFW deployment highlights practical firewall engineering methodology.

* **Challenge 1: Top-Down Firewall Rule Shadowing by `#Default_Network_Policy`**
  * *Issue:* During initial setup, Sophos Firewall automatically generates `#Default_Network_Policy` (Rule `#2`), which allows `LAN -> WAN` for `Any host` and `Any service`. If a newly created rule (`NO-P2P&SOCIAL`) is appended to the bottom of the rule table, the firewall matches Rule `#2` first and never evaluates the restrictive Web and Application filters.
  * *Resolution:* Explicitly set **`Rule position: Top`** when creating `NO-P2P&SOCIAL` (Rule `#5`), placing it at Row `1` above `#Default_Network_Policy` so traffic from `Ubuntu` (`192.168.56.210`) is always evaluated against the custom Web and Application policies first.
* **Challenge 2: Modern Browser QUIC (`UDP 443`) Bypassing Standard Web Inspection**
  * *Issue:* Modern browsers (Firefox and Chrome) frequently use the **QUIC / HTTP/3** protocol over `UDP 443` for major platforms like Facebook, YouTube, and Twitter, which can evade traditional TCP-based TLS/SNI web filters.
  * *Resolution:* Enabled **`Block QUIC protocol`** inside the `NO-P2P&SOCIAL` firewall rule's Web Filtering settings (visible in Figure 28), forcing the client browser to fall back to standard `TCP 443` TLS where the Sophos DPI engine reliably inspects the SNI header and blocks the connection.
* **Challenge 3: HSTS Browser Warnings vs. Custom Block Pages Without SSL/TLS CA Installation**
  * *Issue:* When Sophos Firewall blocks an HSTS-protected HTTPS site (`facebook.com` or `twitter.com`), Firefox displays `Did Not Connect: Potential Security Issue (HSTS)` rather than a branded HTML block page unless the Sophos Root CA certificate is installed in the Ubuntu browser's trust store.
  * *Resolution:* Verified that the connection was effectively terminated by the firewall while documenting that deploying the Sophos Appliance SSL CA certificate to client endpoints enables clean HTTPS decryption and branded block pages in production.

---

## 8. Future Enhancements

- [ ] **Deploy Sophos SSL/TLS Inspection CA Certificate to Ubuntu Client:** Export the Sophos Firewall Signing CA certificate (`Certificates -> Certificate authorities`) and import it into Ubuntu's `/usr/local/share/ca-certificates/` and Firefox trust store to enable full `Decrypt HTTPS during web proxy filtering` and display branded block pages on HSTS domains.
- [ ] **Intrusion Prevention System (IPS) Policy Binding:** Attach the `lantowan_general` IPS policy and `Use zero-day protection` to the `NO-P2P&SOCIAL` rule to inspect permitted web traffic (`wikipedia.org`, `netacad.com`) for exploit payloads and malware downloads.
- [ ] **Time-Based Quota Policies for Social Media:** Experiment with Sophos `Surfing quotas` (`Allowed time quota: 1 Hour`) to allow controlled social media access during lunch hours while enforcing a hard block during core work hours.
- [ ] **Centralized Syslog / Wazuh SIEM Forwarding:** Configure `System services -> Log settings` on the Sophos Firewall (`192.168.56.200`) to stream real-time Web Filter and Application Control drop logs to an external Wazuh SIEM server.

---

## Author & Contact

**Chinaza Nnamani**  
Cybersecurity Professional | Penetration Tester & Cloud Security Consultant  
* **GitHub:** [@ch1n4x4](https://github.com/ch1n4x4)
* **LinkedIn:** [linkedin.com/in/chinaza-nnamani](https://linkedin.com/in/chinaza-nnamani)