# 01 – Thiết Kế VLAN & Subnetting

## Site 1 – Trụ Sở Chính

### Phân Tích Yêu Cầu

| Phòng Ban | VLAN | Số Host Cần | Subnet Chọn | Hosts Tối Đa |
|---|---|---|---|---|
| Hành Chánh | 10 | 3 PCs | 192.168.1.64/26 | 62 |
| Kinh Doanh | 20 | 2 PCs | 192.168.1.128/27 | 30 |
| Giáo Dục | 30 | 2 PCs | 192.168.1.48/28 | 14 |
| IT | 1 | 2 PCs | 192.168.1.160/27 | 30 |
| Server Farm | 1000 | 4 Servers | 192.168.1.192/27 | 30 |

### Chi Tiết Từng Subnet

#### VLAN 10 – Hành Chánh (`192.168.1.64/26`)
```
Network:    192.168.1.64
Broadcast:  192.168.1.127
Mask:       255.255.255.192
Gateway:    192.168.1.65  (Core SVI VLAN 10)
Usable:     192.168.1.66 – 192.168.1.126
```
| Host | IP | Switch – Port |
|---|---|---|
| PC1 | 192.168.1.66 | SW1 fa0/1 |
| PC2 | 192.168.1.67 | SW1 fa0/2 |
| PC6 | 192.168.1.68 | SW2 fa0/1 |

#### VLAN 20 – Kinh Doanh (`192.168.1.128/27`)
```
Network:    192.168.1.128
Broadcast:  192.168.1.159
Mask:       255.255.255.224
Gateway:    192.168.1.129  (Core SVI VLAN 20)
Usable:     192.168.1.130 – 192.168.1.158
```
| Host | IP | Switch – Port |
|---|---|---|
| PC3 | 192.168.1.130 | SW1 fa0/6 |
| PC7 | 192.168.1.131 | SW2 fa0/11 |

#### VLAN 30 – Giáo Dục (`192.168.1.48/28`)
```
Network:    192.168.1.48
Broadcast:  192.168.1.63
Mask:       255.255.255.240
Gateway:    192.168.1.49  (Core SVI VLAN 30)
Usable:     192.168.1.50 – 192.168.1.62
```
| Host | IP | Switch – Port |
|---|---|---|
| PC4 | 192.168.1.50 | SW1 fa0/11 |
| PC8 | 192.168.1.51 | SW2 fa0/16 |

#### VLAN 1 – IT (`192.168.1.160/27`)
```
Network:    192.168.1.160
Broadcast:  192.168.1.191
Mask:       255.255.255.224
Gateway:    192.168.1.161  (Core SVI VLAN 1)
Usable:     192.168.1.162 – 192.168.1.190
```
| Host | IP | Switch – Port |
|---|---|---|
| PC5 | 192.168.1.162 | SW1 còn lại |
| PC9 | 192.168.1.163 | SW2 còn lại |

#### VLAN 1000 – Server Farm (`192.168.1.192/27`)
```
Network:    192.168.1.192
Broadcast:  192.168.1.223
Mask:       255.255.255.224
Gateway:    192.168.1.193  (Core SVI VLAN 1000)
Usable:     192.168.1.194 – 192.168.1.222
```
| Host | IP | Vai Trò | Core Port |
|---|---|---|---|
| S1 | 192.168.1.194 | Web Server (HTTP 80) | fa0/20 |
| S2 | 192.168.1.195 | Dự phòng | fa0/21 |
| S3 | 192.168.1.196 | DHCP Server | fa0/22 |
| S4 | 192.168.1.197 | TFTP Server | fa0/23 |

---

### VTP – VLAN Trunking Protocol

```
Core Switch  →  VTP SERVER  (tạo & quản lý VLAN)
    │
    ├── SW1  →  VTP CLIENT  (nhận VLAN tự động)
    └── SW2  →  VTP CLIENT  (nhận VLAN tự động)

Domain:   SITE1
Password: cisco123
Version:  2
```

> **Lưu ý:** SW3 (Site 2) **không** tham gia VTP domain SITE1 – tạo VLAN thủ công.

### Trunk Ports

| Thiết Bị | Port | Kết Nối Đến | Encapsulation |
|---|---|---|---|
| Core | fa0/1 – fa0/9 | SW1 | dot1q |
| Core | fa0/10 – fa0/19 | SW2 | dot1q |
| SW3 | fa0/24 | R2 | dot1q |

---

## Site 2 – Chi Nhánh

| VLAN | Tên | Subnet | Gateway | Sub-Interface R2 |
|---|---|---|---|---|
| 10 | HANHCHANH | 192.168.2.64/26 | 192.168.2.65 | fa0/0.10 |
| 20 | KINHDOANH | 192.168.2.128/27 | 192.168.2.129 | fa0/0.20 |
| 1 | IT | 192.168.2.160/27 | 192.168.2.161 | fa0/0 (main) |

> **Kiểu routing:** Router-on-a-Stick – R2 xử lý inter-VLAN qua sub-interfaces trên một đường trunk duy nhất đến SW3.
