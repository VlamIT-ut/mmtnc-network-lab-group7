# 🗺️ Network Topology – Chi Tiết Hệ Thống

**Dự án:** Enterprise Multi-Site Network Infrastructure  
**Môn:** Mạng Máy Tính Nâng Cao (MMTNC) – Group 7  
**Bài:** Lab Giữa Kỳ – 16/09/2024

---

## Sơ Đồ Tổng Thể

```
                            INTERNET
                           (8.8.8.0/8)
                                │
                          ──────────────
                         │  ISP Cloud   │
                          ──────────────
                                │ 200.0.0.1/8
                                │
                         [R1]───────────────────────────[R3]
                    f0/0 │ s0/0/0    s0/0/1    s0/0/0 │ f0/0
                 10.0.0.1 │ 20.0.0.1────────20.0.0.x  │ 192.168.3.1/24
                          │                            │
                    f0/24 │                         [PC14]
                  10.0.0.2 │                      192.168.3.2/24
                          │
                    ┌─────────────┐
                    │ CORE SWITCH │  (Layer 3)
                    │  Site 1     │
                    └──┬──┬──┬───┘
                       │  │  │
              fa0/1-9  │  │  │ fa0/10-19     fa0/20-23
                  ┌────┘  │  └────┐          [Server Farm]
                  │       │       │           VLAN 1000
                [SW1]    ...    [SW2]         192.168.1.192/27
                  │               │
              PCs Site1        PCs Site1
              VLAN 10,20,30    VLAN 10,20,30

                          s0/0/0
                    [R2]──────────── (WAN to R1: 20.0.0.0/8)
               f0/0 │
          192.168.2.161/27 (VLAN 1 – IT)
               f0/0.10 → 192.168.2.65/26   (VLAN 10 – HC)
               f0/0.20 → 192.168.2.129/27  (VLAN 20 – KD)
                    │
                  [SW3]
                  fa0/24 (Trunk)
                    │
          ┌─────────┼─────────┐
     fa0/1-10    fa0/11-15  Còn lại
     VLAN 10     VLAN 20    VLAN 1
   [PC10,PC11]   [PC12]    [PC13]
```

---

## Thiết Bị & Vai Trò

| Thiết Bị | Loại | Vai Trò | Site |
|---|---|---|---|
| Core Switch | L3 Switch (3560) | Inter-VLAN Routing, VTP Server, EIGRP | 1 |
| SW1 | L2 Switch (2960) | Access Switch – VLAN 10/20/30 | 1 |
| SW2 | L2 Switch (2960) | Access Switch – VLAN 10/20/30 | 1 |
| R1 | Router (2811) | WAN Hub, EIGRP, NAT, PPP-CHAP | 1 |
| R2 | Router (2811) | Router-on-a-Stick, DHCP, EIGRP | 2 |
| SW3 | L2 Switch (2960) | Access Switch – VLAN 10/20 | 2 |
| R3 | Router (2811) | Remote Office Gateway, NAT | 3 |
| S1 | Server | Web Server (HTTP Port 80) | 1 |
| S2 | Server | Dự phòng | 1 |
| S3 | Server | DHCP Server – Site 1 | 1 |
| S4 | Server | TFTP Server – Backup cấu hình | 1 |

---

## Site 1 – Trụ Sở Chính

### Kết Nối Vật Lý

```
Core Switch
├── fa0/1  - fa0/9   → Trunk → SW1
├── fa0/10 - fa0/19  → Trunk → SW2
├── fa0/20           → Access VLAN 1000 → S1 (Web)
├── fa0/21           → Access VLAN 1000 → S2
├── fa0/22           → Access VLAN 1000 → S3 (DHCP)
├── fa0/23           → Access VLAN 1000 → S4 (TFTP)
└── fa0/24           → Routed Port (no switchport) → R1 fa0/0

SW1
├── fa0/1  - fa0/5   → Access VLAN 10  → PC1, PC2, ...
├── fa0/6  - fa0/10  → Access VLAN 20  → PC3, ...
└── fa0/11 - fa0/15  → Access VLAN 30  → PC4, ...

SW2
├── fa0/1  - fa0/10  → Access VLAN 10  → PC6, ...
├── fa0/11 - fa0/15  → Access VLAN 20  → PC7, ...
└── fa0/16 - fa0/18  → Access VLAN 30  → PC8, ...
```

### VLAN Design

| VLAN | Tên | Subnet | Gateway (SVI) | Usable IPs | Hosts tối đa |
|---|---|---|---|---|---|
| 1 | IT (default) | 192.168.1.160/27 | 192.168.1.161 | .162 – .190 | 30 |
| 10 | HANHCHANH | 192.168.1.64/26 | 192.168.1.65 | .66 – .126 | 62 |
| 20 | KINHDOANH | 192.168.1.128/27 | 192.168.1.129 | .130 – .158 | 30 |
| 30 | GD | 192.168.1.48/28 | 192.168.1.49 | .50 – .62 | 14 |
| 1000 | SERVER | 192.168.1.192/27 | 192.168.1.193 | .194 – .222 | 30 |

### VTP Configuration

| Tham số | Giá trị |
|---|---|
| VTP Mode | Core: **Server** / SW1, SW2: **Client** |
| VTP Domain | `SITE1` |
| VTP Password | `cisco123` |
| VTP Version | 2 |

---

## Site 2 – Chi Nhánh

### Kết Nối Vật Lý

```
R2
├── fa0/0        → Trunk → SW3 fa0/24
│   ├── fa0/0.10 → Sub-interface VLAN 10 (encap dot1q)
│   └── fa0/0.20 → Sub-interface VLAN 20 (encap dot1q)
└── s0/0/0       → WAN Serial → R1 s0/0/0

SW3
├── fa0/1  - fa0/10  → Access VLAN 10 → PC10, PC11
├── fa0/11 - fa0/15  → Access VLAN 20 → PC12
├── fa0/16 - fa0/24  → Access VLAN 1  → PC13
└── fa0/24           → Trunk → R2 fa0/0
```

### VLAN Design

| VLAN | Tên | Subnet | Gateway | Ghi Chú |
|---|---|---|---|---|
| 1 | IT | 192.168.2.160/27 | 192.168.2.161 | R2 fa0/0 (main) |
| 10 | HANHCHANH | 192.168.2.64/26 | 192.168.2.65 | R2 fa0/0.10 |
| 20 | KINHDOANH | 192.168.2.128/27 | 192.168.2.129 | R2 fa0/0.20 |

> **Kiểu routing:** Router-on-a-Stick (R2 đóng vai trò gateway cho tất cả VLAN qua sub-interfaces)

---

## Site 3 – Văn Phòng Đại Diện

```
R3
├── fa0/0  → LAN 192.168.3.0/24 → PC14
└── s0/0/0 → VPN/WAN → Internet
```

| Thiết Bị | IP | Ghi Chú |
|---|---|---|
| R3 fa0/0 | 192.168.3.1/24 | LAN Gateway |
| PC14 | 192.168.3.2/24 | Client |

---

## WAN & Liên Kết Giữa Các Site

```
Core ──(10.0.0.0/8)── R1 ──(20.0.0.0/8)── R2
                       │
                  (200.0.0.0/8)
                    Internet / VPN
                       │
                      R3 ──(192.168.3.0/24)── PC14
```

| Liên Kết | Thiết Bị A | IP A | Thiết Bị B | IP B | Loại |
|---|---|---|---|---|---|
| Core – R1 | Core fa0/24 | 10.0.0.2/8 | R1 fa0/0 | 10.0.0.1/8 | Ethernet |
| R1 – R2 | R1 s0/0/0 | 20.0.0.1/8 | R2 s0/0/0 | 20.0.0.2/8 | Serial PPP-CHAP |
| R1 – Internet | R1 s0/0/1 | 200.0.0.6/8 | ISP | 200.0.0.1/8 | Serial |
| R3 – Internet | R3 s0/0/0 | — | ISP | — | Serial |

---

## Luồng Traffic Quan Trọng

### PC (Site 1) → Internet
```
PC → Core Switch (inter-VLAN) → R1 → NAT PAT → Internet
```

### PC (Site 2) → Internet
```
PC → SW3 → R2 (Router-on-a-Stick) → R2 WAN → R1 → NAT PAT → Internet
```

### Internet → Web Server (S1)
```
Internet → R1 s0/0/1 (200.0.0.6:80) → NAT Static → S1 (192.168.1.194:80)
```

### Site 1 ↔ Site 3 (VPN)
```
192.168.1.0/24 ←→ R1 ←→ R3 ←→ 192.168.3.0/24
(Không đi qua NAT – ACL loại trừ traffic VPN)
```

### PC (Site 1/2) → DHCP
```
PC (DHCP Discover) → Core VLAN SVI → ip helper-address → S3 (192.168.1.196)
S3 → DHCP Offer → Core → PC
```

---

## Giao Thức Sử Dụng

| Giao Thức | Áp Dụng | Thiết Bị |
|---|---|---|
| IEEE 802.1Q (dot1q) | VLAN Trunking | Core, SW1, SW2, SW3, R2 |
| VTP v2 | VLAN propagation | Core (Server), SW1/SW2 (Client) |
| EIGRP AS 10 | Dynamic Routing | Core, R1, R2 |
| PPP + CHAP | WAN Authentication | R1 ↔ R2 |
| NAT PAT (Overload) | Internet Access | R1 (Site1), R3 (Site3) |
| NAT Static TCP | Inbound Web | R1 (Port 80) |
| DHCP | IP tự động | S3 (Site1), R2 (Site2) |
| TFTP | Backup Config | S4 |
| STP PortFast | Edge Ports | SW1, SW2, SW3 |

---

*Xem thêm chi tiết cấu hình từng thiết bị trong thư mục `configs/`.*
