<div align="center">

# 🛡️ GRE over IPsec VPN
### OSPF Through an Encrypted Tunnel, with Tunnel Protection – EVE-NG

![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![EVE-NG](https://img.shields.io/badge/EVE--NG-Lab-blue?style=for-the-badge)
![CCNP](https://img.shields.io/badge/Level-CCNP-orange?style=for-the-badge)
![VPN](https://img.shields.io/badge/VPN-GRE%20over%20IPsec-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

</div>

---

## 🎯 Project Overview

GRE and IPsec each solve half of the problem:

| | Carries multicast (OSPF, EIGRP) | Encrypts |
|---|---|---|
| GRE alone | ✅ | ❌ |
| IPsec with a crypto map | ❌ | ✅ |
| **GRE over IPsec** | ✅ | ✅ |

This lab wraps the LAN traffic in GRE, then encrypts the GRE packet with IPsec. OSPF runs through the tunnel and learns the remote LAN.

| Item | Detail |
|---|---|
| Platform | EVE-NG, Cisco IOL (IOS XE 17.18) |
| Devices | 3 routers, 2 switches, 2 VPCS |
| Tunnel | GRE, `10.1.1.0/30` |
| Phase 1 (IKEv1) | AES-256, SHA, pre-shared key, DH group 14 |
| Phase 2 (IPsec) | ESP AES-256, SHA-HMAC, **transport mode** |
| Applied with | `tunnel protection ipsec profile` (no crypto map, no crypto ACL) |

## 🗺️ Topology

![Topology](topology.png)

| Device | Interface | Address |
|---|---|---|
| R1 | E0/1 (WAN) | 1.1.1.1 |
| R1 | E0/0 (LAN) | 192.168.10.1 |
| R1 | Tunnel0 | 10.1.1.1/30 |
| R3 | E0/0 (WAN) | 2.1.1.1 |
| R3 | E0/1 (LAN) | 192.168.20.1/24 |
| R3 | Tunnel0 | 10.1.1.2/30 |
| VPC6 / VPC7 | eth0 | 192.168.10.2 / 192.168.20.2 |

> 📝 Two typing errors in the diagram: R3's tunnel address is **10.1.1.2** and VPC6 is **192.168.10.2**. The test output below confirms both.

---

## ⚙️ Configuration (R1)

```cisco
! Underlay: only the WAN link
router ospf 1
 network 1.1.1.0 0.255.255.255 area 0

! Overlay: the LAN and the tunnel
router ospf 2
 network 192.168.10.0 0.255.255.255 area 0
 network 10.1.1.0 0.0.0.3 area 0

! GRE tunnel
interface Tunnel0
 ip address 10.1.1.1 255.255.255.252
 tunnel source Ethernet0/1
 tunnel destination 2.1.1.1

! IPsec
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 14
crypto isakmp key mykey address 2.1.1.1
crypto ipsec transform-set 15 esp-aes 256 esp-sha-hmac
 mode transport
crypto ipsec profile gre-prof
 set transform-set 15

! Encrypt everything that leaves the tunnel
interface Tunnel0
 tunnel protection ipsec profile gre-prof
```

### R3: the differences

```cisco
router ospf 1
 network 2.1.1.0 0.255.255.255 area 0
router ospf 2
 network 192.168.20.0 0.255.255.255 area 0
 network 10.1.1.0 0.0.0.3 area 0
interface Tunnel0
 ip address 10.1.1.2 255.255.255.252
 tunnel source Ethernet0/0
 tunnel destination 1.1.1.1
crypto isakmp key mykey address 1.1.1.1
```

> ⚠️ `mykey` is a lab-only key. Use a long random key in a real network.

### Design choices

- **Two OSPF processes.** Process 1 only makes the tunnel endpoints reachable. Process 2 carries the LANs through the tunnel. The transit router never learns the private networks, and the tunnel destination is never learned through the tunnel itself.
- **Transport mode.** GRE already adds an outer IP header, so IPsec tunnel mode would add a second one. Transport mode saves 20 bytes per packet.

---

## ✅ Verification

### 1. Site A to Site B
![VPC6 trace](01-vpc6-ping-trace.png)

```text
VPCS> trace 192.168.20.2
 1   192.168.10.1
 2   10.1.1.2
 3   *192.168.20.2
```

Hop 2 is the tunnel address. The transit router does not appear.

### 2. IKE and IPsec SAs on R1
![R1 SA](02-r1-isakmp-ipsec-sa.png)

```text
local  ident (addr/mask/prot/port): (1.1.1.1/255.255.255.255/47/0)
remote ident (addr/mask/prot/port): (2.1.1.1/255.255.255.255/47/0)
#pkts encaps: 35, #pkts encrypt: 35, #pkts digest: 35
#pkts decaps: 32, #pkts decrypt: 32, #pkts verify: 32
in use settings ={Transport, }
```

**Protocol 47 is GRE.** This line proves that IPsec is encrypting the GRE packets. The counters prove that real traffic is encrypted in both directions.

### 3. IKE and IPsec SAs on R3
![R3 SA](03-r3-isakmp-ipsec-sa.png)

R3's outbound SPI `0x860F129B` is R1's inbound SPI, and the reverse. The two ends share the same pair of SAs.

### 4. Crypto session on R3
![Crypto session](04-r3-crypto-session.png)

`UP-ACTIVE`, 2 active SAs, `permit 47`, **0 drops**.

### 5. CEF: the remote LAN is behind the tunnel
![CEF](05-r1-cef-tunnel.png)

### 6. Site B to Site A
![VPC7 trace](06-vpc7-ping-trace.png)

---

## 🏆 Key Takeaways

1. GRE gives flexibility, IPsec gives security. Together they carry routing protocols safely.
2. `tunnel protection` replaces the crypto map and the crypto ACL.
3. Look for **protocol 47** in `show crypto ipsec sa` to confirm GRE over IPsec.
4. A tunnel that is up is not proof of encryption. The **encrypt/decrypt counters** are.
5. **GRE over IPsec** and **IPsec over GRE** are different designs. Here GRE is inside and IPsec is outside.

## 🛠️ Troubleshooting

| Problem | Check |
|---|---|
| Tunnel up, no ping | Is `tunnel protection` applied on **both** ends? |
| No IKE SA | Policy and key on both peers, and reachability of the public addresses |
| Encaps rise, decaps stay at 0 | The problem is on the far side or in the return path |
| Large packets fail | `ip mtu 1400` and `ip tcp adjust-mss 1360` on the tunnel |

## 🚀 Possible Improvements

- Move to IKEv2, SHA-256 and PFS.
- Compare with a pure IPsec tunnel (`tunnel mode ipsec ipv4`), which removes the GRE header.
- Grow the design to many branches with DMVPN.

**Related labs:** [GRE Tunnel](https://github.com/Maazkhan7/GRE-Tunnel-Connecting-Two-Branches-over-an-ISP) · [Site-to-Site IPsec](https://github.com/Maazkhan7/Site-to-Site-IPsec-VPN-IKEv1-AES-256-Crypto-Map)

## 📁 Files

| File | Description |
|---|---|
| `topology.png` | Topology with command boxes |
| `01` – `06` `.png` | Verification screenshots |
| `gre-over-ipsec-eve-ng-lab.zip` | EVE-NG lab export (topology only, no saved device configurations) |

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7)

</div>
