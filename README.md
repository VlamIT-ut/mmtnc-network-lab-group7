# 🌐 Enterprise Multi-Site Network Infrastructure
### MMTNC – Group 7 | Lab Final Exam

![Network](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![VLAN](https://img.shields.io/badge/VLANs-5%20Configured-success?style=for-the-badge)
![Sites](https://img.shields.io/badge/Sites-3%20Locations-orange?style=for-the-badge)
![Protocol](https://img.shields.io/badge/Routing-EIGRP-blue?style=for-the-badge)
![VPN](https://img.shields.io/badge/VPN-Site--to--Site-red?style=for-the-badge)

---

## 📋 Tổng Quan Dự Án

Đây là dự án cá nhân – thiết kế và triển khai **toàn bộ** hạ tầng mạng doanh nghiệp đa site cho môn **Mạng Máy Tính Nâng Cao**. Hệ thống bao gồm 3 chi nhánh (Site 1, 2, 3) được kết nối qua WAN, áp dụng đầy đủ các công nghệ mạng doanh nghiệp thực tế — toàn bộ từ thiết kế, cấu hình đến kiểm thử đều do **tôi thực hiện độc lập**.

| Hạng Mục | Mô Tả |
|---|---|
| **Tác giả** | Nguyễn Hữu Văn Lâm |
| **Môn học** | Mạng Máy Tính Nâng Cao (MMTNC) |
| **Bài thi** | Lab Giữa Kỳ – 16/09/2024 |
| **Phạm vi** | 12 yêu cầu, 3 site, toàn bộ tự thực hiện |

---

## 🗺️ Kiến Trúc Mạng

```
                        INTERNET (8.8.8.x)
                              │
                         [ISP Router]
                         200.0.0.1/8
                              │
                   ┌──────────┴──────────┐
                   │          s0/0/1     │
                  [R1]──────────────────[R3]
              s0/0/0│    WAN Link         │f0/0
               20.0.0.1/8          192.168.3.1/24
                   │f0/0               SITE 3
              10.0.0.1/8           └── PC14
                   │
            [CORE SWITCH]──────────[R2] (s0/0/0: 20.0.0.2)
            10.0.0.2/8              │f0/0
                   │                │ (Router-on-a-Stick)
         ┌─────────┤──────────┐   [SW3]──SITE 2
        [SW1]    [SW2]   [Servers]    ├─ VLAN10: HC (192.168.2.64/26)
         SITE 1   SITE 1  VLAN1000   ├─ VLAN20: KD (192.168.2.128/27)
                          192.168.1.192/27  └─ VLAN1: IT (192.168.2.160/27)
```

---

## 📁 Cấu Trúc Repository

```
📦 network-project/
├── 📄 README.md                    ← Tài liệu chính (file này)
├── 📄 TOPOLOGY.md                  ← Sơ đồ & mô tả chi tiết
├── 📄 IP_ADDRESSING.md             ← Bảng địa chỉ IP toàn hệ thống
├── 🗂️ configs/
│   ├── 🗂️ site1/
│   │   ├── core-switch.txt         ← Cấu hình Core Switch (Layer 3)
│   │   ├── sw1.txt                 ← Cấu hình SW1
│   │   └── sw2.txt                 ← Cấu hình SW2
│   ├── 🗂️ site2/
│   │   ├── r2.txt                  ← Cấu hình Router R2
│   │   └── sw3.txt                 ← Cấu hình SW3
│   ├── 🗂️ site3/
│   │   └── r3.txt                  ← Cấu hình Router R3
│   └── r1.txt                      ← Cấu hình Router R1 (WAN Hub)
├── 🗂️ docs/
│   ├── 01-vlan-design.md           ← Thiết kế VLAN & Subnetting
│   ├── 02-routing.md               ← EIGRP Routing Design
│   ├── 03-vpn.md                   ← VPN Site-to-Site
│   ├── 04-nat.md                   ← NAT Dynamic (PAT) & Static
│   ├── 05-dhcp.md                  ← DHCP Servers (Site 1 & 2)
│   ├── 06-security.md              ← ACL, PPP-CHAP, Port Security
│   └── 07-backup.md                ← TFTP Backup Procedure
└── 📄 LabGK16092024_Group07.pkt    ← File Cisco Packet Tracer
```

---

## ✅ Danh Sách Yêu Cầu & Tiến Độ

| # | Yêu Cầu | Công Nghệ | Trạng Thái |
|---|---|---|---|
| 1 | VLAN Site 1 (HC/KD/GD/IT/Server) | VTP, Trunk, Layer 3 | ✅ Hoàn thành |
| 2 | VLAN Site 2 (HC/KD/IT) | Router-on-a-Stick, Subinterface | ✅ Hoàn thành |
| 3 | Routing Site 1 & 2 | EIGRP AS 10 | ✅ Hoàn thành |
| 4 | VPN Site 1, 2 & 3 | Default Route + VPN | ✅ Hoàn thành |
| 5 | NAT Dynamic – Site 1 & 3 | PAT (Overload) + ACL | ✅ Hoàn thành |
| 6 | NAT Static – Web Server | Static NAT TCP Port 80 | ✅ Hoàn thành |
| 7 | DHCP Site 1 | Server DHCP + Helper-Address | ✅ Hoàn thành |
| 8 | DHCP Site 2 | R2 làm DHCP Server | ✅ Hoàn thành |
| 9 | PPP-CHAP (R1–R2) | PPP Encapsulation + CHAP | ✅ Hoàn thành |
| 10 | Access-List | Extended & Standard ACL | ✅ Hoàn thành |
| 11 | Port Security | Sticky MAC, Shutdown unused | ✅ Hoàn thành |
| 12 | Backup cấu hình via TFTP | TFTP to Server 4 | ✅ Hoàn thành |

---

## 🏗️ Chi Tiết Từng Site

### 📍 Site 1 – Trụ Sở Chính

| Phòng Ban | VLAN | Subnet | Gateway | Switches |
|---|---|---|---|---|
| Hành Chánh | 10 | 192.168.1.64/26 | 192.168.1.65 | SW1(1-5), SW2(1-10) |
| Kinh Doanh | 20 | 192.168.1.128/27 | 192.168.1.129 | SW1(6-10), SW2(11-15) |
| Giáo Dục | 30 | 192.168.1.48/28 | 192.168.1.49 | SW1(11-15), SW2(16-18) |
| IT | 1 | 192.168.1.160/27 | 192.168.1.161 | Còn lại |
| Server Farm | 1000 | 192.168.1.192/27 | 192.168.1.193 | Core(20-23) |

> **VTP Domain:** `SITE1` | **VTP Password:** `cisco123`

### 📍 Site 2 – Chi Nhánh

| Phòng Ban | VLAN | Subnet | Gateway |
|---|---|---|---|
| Hành Chánh | 10 | 192.168.2.64/26 | 192.168.2.65 |
| Kinh Doanh | 20 | 192.168.2.128/27 | 192.168.2.129 |
| IT | 1 | 192.168.2.160/27 | 192.168.2.161 |

### 📍 Site 3 – Văn Phòng Đại Diện

| Thiết Bị | IP | Ghi Chú |
|---|---|---|
| R3 fa0/0 | 192.168.3.1/24 | Gateway |
| PC14 | 192.168.3.2/24 | User device |

---

## 🔐 Cấu Hình Bảo Mật

### Access Control Lists (ACL)
- **ACL 101** (Extended): Cấm VLAN 10 (Hành Chánh) truy cập `8.8.8.2:80` (Yahoo)
- **ACL 1** (Standard): Cấm `8.8.8.8` (Google) truy cập vào VLAN 1000 (Server Farm)

### PPP-CHAP Authentication
- Xác thực hai chiều giữa R1 và R2 trên đường WAN serial

### Port Security
- Giới hạn 1 MAC/port trên tất cả access ports
- Tự động shutdown các port không sử dụng
- Violation mode: `restrict`

---

## 🌐 NAT Summary

| Loại | Rule | Mục Đích |
|---|---|---|
| PAT (Overload) | `192.168.1.0/24` → `s0/0/1` | Site 1 → Internet |
| PAT (Overload) | `192.168.3.0/24` → `s0/0/0` | Site 3 → Internet |
| Static TCP | `192.168.1.194:80` ↔ `200.0.0.6:80` | Public access Web Server |

---

## 🚀 Hướng Dẫn Triển Khai

### Thứ Tự Cấu Hình (Khuyến Nghị)

```
1. Core Switch (VLAN + VTP Server + IP Routing)
   ↓
2. SW1, SW2 (VTP Client + Port Assignment)
   ↓
3. R1 (WAN Links + EIGRP + NAT + PPP-CHAP)
   ↓
4. R2 (Router-on-a-Stick + EIGRP + DHCP + PPP-CHAP)
   ↓
5. R3 (Default Route + NAT)
   ↓
6. DHCP Server (Pool Configuration)
   ↓
7. ACL + Port Security
   ↓
8. TFTP Backup
```

### Kiểm Tra Kết Nối

```bash
# Kiểm tra VLAN
show vlan brief
show vtp status
show interfaces trunk

# Kiểm tra Routing
show ip route
show ip eigrp neighbors
ping 192.168.2.65  # Site 1 → Site 2

# Kiểm tra NAT
show ip nat translations
show ip nat statistics

# Kiểm tra DHCP
show ip dhcp binding
show ip dhcp pool
```

---

## 📦 File Packet Tracer

Tải file `.pkt` và mở bằng **Cisco Packet Tracer 8.x+**:

```
LabGK16092024_Group07.pkt
```

![Network Topology](topology-screenshot.png)
> Sơ đồ mạng đầy đủ 3 site: Site 1 (trái), Site 2 (phải), Site 3 (trên phải), kết nối qua Internet (giữa)

---

## 👤 Tác Giả

** Nguyễn Hữu Văn Lâm **  
**Môn học:** Mạng Máy Tính Nâng Cao (MMTNC) – Group 7  
**Bài:** Lab Giữa Kỳ – 16/09/2024

> Toàn bộ dự án — từ thiết kế subnet, cấu hình thiết bị, đến kiểm thử tích hợp — được thực hiện độc lập.

---

*Mọi thay đổi cấu hình được commit rõ ràng theo convention. Xem `GITHUB_SETUP.md` để biết thêm chi tiết.*
