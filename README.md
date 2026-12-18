# Sunshine Dental: Small Business Network (Cisco Packet Tracer)

I designed and simulated a small network for a fictional dental office in Cisco Packet Tracer, using a router-on-a-stick design. I configured all of the network devices, connected them, secured them, tested them, and troubleshot them.

**Tools:** Cisco Packet Tracer (Cisco 2911 router, two Cisco 2960 switches)
**Skills:** VLANs, 802.1Q trunking, inter-VLAN routing (router-on-a-stick), DHCP, ACLs, SSH, switch hardening, troubleshooting

---

## The scenario

Sunshine Dental is a one-floor office in Miami with:

- **Front desk:** 4 PCs and a printer
- **Clinical (exam rooms):** 6 PCs
- **Office / IT:** 2 PCs and a server
- **Guest Wi-Fi** for the waiting room

**Requirements**
1. Each group is on its own separate network.
2. Everyone can reach the internet.
3. Guests can **only** reach the internet, not anything inside the office.

---

## Network layout

![Network topology](screenshots/02-cabling.png)

I used two switches instead of one. One switch could fit every device, but in a real office the front desk and exam rooms are in different parts of the building, so a switch near each area avoids long cable runs. If one switch goes down, it doesn't take out the whole office. It also meant the two switches had to share all the VLANs over a trunk, which I wanted to practice.

- **R1** (router): connects to SW1 with one trunk cable and does all routing between VLANs
- **SW1** (front of office): front desk, printer, guest Wi-Fi access point
- **SW2** (exam rooms / back office): clinical PCs, office PCs, server

---

## Addressing plan

| VLAN | Name | Subnet | Gateway | Who's on it |
|---|---|---|---|---|
| 10 | FRONT-DESK | 192.168.10.0/24 | 192.168.10.1 | 4 PCs + printer |
| 20 | CLINICAL | 192.168.20.0/24 | 192.168.20.1 | 6 PCs |
| 30 | OFFICE | 192.168.30.0/24 | 192.168.30.1 | 2 PCs + server |
| 40 | GUEST | 192.168.40.0/24 | 192.168.40.1 | Guest Wi-Fi devices |
| 99 | NET-MGMT | 192.168.99.0/24 | 192.168.99.1 | Switches only (SW1: 192.168.99.2, SW2: 192.168.99.3) |
| 998 | PARKING | — | — | Unused switch ports (all shut down) |
| 999 | NATIVE-UNUSED | — | — | Nothing (native VLAN on trunks) |

The VLAN number is always the third number of the subnet (VLAN 20 → 192.168.20.x), and the gateway always ends in .1. That makes it easy to tell which VLAN a device is on just from its address.

### Port map

```
SW1 (front of office)
  Fa0/1–Fa0/5   Front desk PCs + printer   VLAN 10, access
  Fa0/6         Guest access point         VLAN 40, access
  Fa0/7–Fa0/24  Unused                     VLAN 998, shut down
  Gi0/1         Trunk to R1 Gi0/0          native VLAN 999
  Gi0/2         Trunk to SW2 Gi0/1         native VLAN 999

SW2 (exam rooms / back office)
  Fa0/1–Fa0/6   Clinical PCs               VLAN 20, access
  Fa0/7–Fa0/9   Office PCs + server        VLAN 30, access
  Fa0/10–Fa0/24 Unused                     VLAN 998, shut down
  Gi0/1         Trunk to SW1 Gi0/2         native VLAN 999
  Gi0/2         Unused                     VLAN 998, shut down
```

---

## What I built

### 1. VLANs and trunking

- Created the VLANs on both switches and put each device's port in its department's VLAN (access ports).
- Set the links between the switches and to the router as 802.1Q trunks, so one cable carries every VLAN.
- SW1 needed VLANs 20 and 30 even though no clinical or office devices plug into it, because that traffic passes through SW1 on its way to the router. A switch drops traffic for a VLAN it doesn't know.

![VLANs on SW1](screenshots/03-sw1-vlans-created.png)

### 2. Inter-VLAN routing (router-on-a-stick)

**Why is a router needed between VLANs?**
Each VLAN is its own separate network with its own subnet. Switches can only forward traffic within the same VLAN. A router is needed to route between networks and get traffic from one VLAN to another.

**What do a subinterface and `encapsulation dot1Q` do?**
A subinterface is a virtual port inside of a physical port. Using subinterfaces, one cable can serve multiple VLANs. The `encapsulation dot1Q` command tells the subinterface which VLAN it is assigned to. The subinterfaces also get their own IP addresses that act as the VLAN's gateway.

```
interface gi0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
```

**The trip from a front desk PC to a clinical PC:**
The PC sees that it needs to reach a destination outside of its network, so it sends it to its gateway. The switch tags it and sends it up to the VLAN 10 subinterface in the router. The router sees that the destination belongs to a different VLAN, re-tags it, then sends it back down to the switch, where it travels down and reaches the clinical PC.

**How I proved it works:**
`show ip interface brief` on the router proves that each subinterface has the right IP and is up/up. Ping tests whether devices in different VLANs can reach each other. Tracert shows the path that the traffic takes to reach its destination. The front desk PC's gateway was the first hop, then the clinical PC. This confirmed that the traffic went through the router, as tracert tracks router hops. TTL (time to live) also went from 128 to 127, which proves that it passed through exactly one router.

**The weakness:**
Everything hinges on the one cable connecting SW1 and all of the VLANs to the router. It can become a bottleneck, and that link could become a point of failure. In larger networks, you would use a Layer 3 switch, which can route between VLANs on its own.

![Router subinterfaces](screenshots/06-r1-subinterfaces.png)

### 3. DHCP

- The router hands out addresses automatically, with one pool per VLAN.
- Addresses .1–.10 in each VLAN are reserved, so PCs start getting addresses at .11.
- The printer (192.168.10.2) and server (192.168.30.2) have fixed addresses, because people need to find them at the same address every time. End devices get DHCP, and infrastructure and shared devices get static IPs.
- No DHCP pool for VLAN 99, because network equipment should always have fixed addresses.

![DHCP bindings](screenshots/11-dhcp-bindings.png)

### 4. Security

| What | Why |
|---|---|
| **Guest ACL** on R1 (`GUEST-BLOCK`, inbound on Gi0/0.40): denies guest traffic to VLANs 10, 20, 30, and 99, then permits everything else | Guests should only reach the internet. Without it, the router connects every VLAN back together. |
| **Native VLAN changed from 1 to 999** (an empty VLAN) on every trunk | Prevents VLAN hopping (double tagging), which needs the attacker to be in the native VLAN |
| **Unused ports moved to VLAN 998 and shut down** | A port that's on is a live wall jack anyone could plug into. The parking VLAN is kept separate from the native VLAN. |
| **Passwords:** `enable secret`, console password, `service password-encryption`, login banner | Nobody can walk up to a device and change its settings |
| **SSH only (Telnet off)**, with a user account on each device | SSH encrypts everything. Telnet sends passwords as readable text. |
| **Login ACL** (`access-class`) on every device's remote login lines: only the office VLAN (30) can SSH in | Only IT should be able to manage the network. This also closed a gap where guests could reach the router's login screen. |

```
ip access-list extended GUEST-BLOCK
 deny   ip 192.168.40.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny   ip 192.168.40.0 0.0.0.255 192.168.20.0 0.0.0.255
 deny   ip 192.168.40.0 0.0.0.255 192.168.30.0 0.0.0.255
 deny   ip 192.168.40.0 0.0.0.255 192.168.99.0 0.0.0.255
 permit ip any any
```

**Before and after the guest ACL:**

| Before | After |
|---|---|
| ![Guest reaches server](screenshots/12-guest-reaches-server.png) | ![Guest blocked](screenshots/13-guest-blocked.png) |

---

## Testing

| # | Test | Expected | Result |
|---|---|---|---|
| 1 | Front desk → printer | Reply | Reply |
| 2 | Clinical → office server | Reply | Reply |
| 3 | Guest → its gateway | Reply | Reply |
| 4 | Guest → printer | Blocked | Blocked |
| 5 | Guest → office server | Blocked | Blocked |
| 6 | Guest → switch | Blocked | Blocked |
| 7 | Office → SSH into switch | Login | Login |
| 8 | Clinical → SSH into switch | Refused | Refused |
| 9 | Office → Telnet into switch | Refused | Refused |
| — | Guest → SSH into router | Refused | Refused |

![Guest tests](screenshots/27-final-guest-tests.png)
![Login tests](screenshots/28-final-login-tests.png)

---

## Problems I ran into while building

**A trunk that wouldn't come up.** Gi0/1 on SW1 still showed in VLAN 1 even after I set it as a trunk. I checked `show interfaces gi0/1 switchport` and found it was configured as a trunk but operationally down, because R1's port was still shut down (router ports are off by default). Once I turned on the router port, the trunk came up.

**"Address already in use" on the printer.** When I set the printer to 192.168.10.2, I got an "address already in use" error. FD-PC1 still had that address as a static IP from my testing. I moved FD-PC1 to DHCP, which freed the address for the printer.

**Every test failing, even the ones that should work.** When I first tested the guest ACL, every ping failed. I checked the router and found the prompt said "Router" instead of "R1," the main port was shut down, and the subinterfaces were missing. I had opened the wrong Packet Tracer file. I found the right one, rebuilt the ACL there, and retested. What I learned: before trusting that something is blocked, check that the things that should work still work.

**Native VLAN mismatch.** I changed the native VLAN from 1 to an unused VLAN (999) to prevent VLAN hopping. After changing SW1 first, Spanning Tree reported an inconsistent native VLAN and blocked the port. Once I matched SW2, the port unblocked.

![Native VLAN mismatch](screenshots/15-native-vlan-mismatch.png)

---

## Break-and-fix tickets

To practice troubleshooting, I made a copy of the finished network, broke one thing at a time on purpose, and worked each one like a help desk ticket.

### Ticket 1: Front desk PC can't get on the network
*(I shut the port down on purpose to practice troubleshooting.)*
- **Symptom:** Front desk computer 2 couldn't get onto the network. Its IP address, gateway, and subnet mask were all blank.
- **What I checked:** The cable on the network map, then the port status on the switch.
- **What I found:** The cable was red, meaning the link wasn't up. On SW1, port Fa0/2 showed "administratively down," which means a command turned it off, not a broken cable.
- **Fix:** Used `no shutdown` on Fa0/2 to turn it back on.
- **Hiccup:** The first DHCP request after the fix failed, because the switch does a 30-second loop check before passing traffic on a new link. Waiting and trying again worked.
- **How I confirmed:** FD-PC2 got 192.168.10.11 from DHCP and successfully pinged its gateway, 192.168.10.1.

### Ticket 2: Exam room 3 PC can log into the switches
*(I put the port in the wrong VLAN on purpose to practice troubleshooting.)*
- **Symptom:** A security check found that the exam room 3 computer could log into the network switches. Only the office should be able to do that.
- **What I checked:** I matched the MAC address on SW2 port Fa0/3 to the PC's physical address to confirm it was CLIN-PC3. Then I checked its IP address and which VLAN its port was in.
- **What I found:** CLIN-PC3 had 192.168.30.13, an office address. On SW2, Fa0/3 was in VLAN 30 (Office), while the ports around it were in VLAN 20 (Clinical).
- **Cause:** The port was set to the wrong VLAN (I changed it manually). The login rule allows any PC with a 192.168.30.x address, so it let CLIN-PC3 in. The rule only checks the address, not where the PC actually is.
- **Fix:** On SW2, changed Fa0/3 back to VLAN 20.
- **How I confirmed:** I renewed DHCP, and CLIN-PC3 got 192.168.20.14 (the clinical subnet). Then I tried SSH into SW2 again, and it was refused.

### Ticket 3: Exam rooms can't reach anything
*(I removed VLAN 20 from a trunk on purpose to practice troubleshooting.)*
- **Symptom:** Nobody in the exam rooms could reach anything, but the office in the back was working fine.
- **What I checked:** First I pinged from CLIN-PC1. It could reach another clinical PC (CLIN-PC3), but not its gateway (192.168.20.1). The office could still reach its gateway. That pointed to the trunk, since clinical traffic has to cross it to get to the router. Then I checked the trunks on both switches with `show interfaces trunk`.
- **What I found:** SW2's end of the trunk looked normal. On SW1, Gi0/2 (the trunk to SW2) said "1-19,21-1005," which means every VLAN except 20 was allowed.
- **Cause:** VLAN 20 had been removed from the trunk (I removed it with a command), so clinical traffic couldn't cross from SW2 to SW1 and reach the router.
- **Fix:** On SW1 Gi0/2, added it back with `switchport trunk allowed vlan add 20`.
- **How I confirmed:** CLIN-PC1 pinged its gateway, 192.168.20.1, with 4 out of 4 replies.

![Ticket 3: trunk missing VLAN 20](screenshots/37-ticket3-found.png)

---

## Limitations

- **No internet connection is simulated.** "Guests can reach the internet" was tested by confirming guests can reach their gateway and aren't blocked from anything outside the internal networks.
- **Router-on-a-stick** puts all routing on one link, so it can bottleneck and is a single point of failure. A larger network would use a Layer 3 switch.
- **Lab-only passwords.** The same passwords are used on every device, and anyone who opens the `.pkt` file can see the configs. A real network would use unique passwords and a central login system.

---

## What I learned

- How routers and switches work together to move traffic, and the difference between them: switches move traffic within a VLAN, and routers move it between VLANs
- How to create VLANs and set up trunking
- The importance of ACLs, and how to make one
- The convenience of DHCP, and how to configure it
- Before trusting that something is blocked, check that the things that should work still work
- Always check both ends of a link
- Saving the device config and saving the project file are two different things, and you need both

---

## Files

- `SunshineDental.pkt`: the finished network (open in Cisco Packet Tracer)
- `screenshots/`: every step of the build, numbered in order
