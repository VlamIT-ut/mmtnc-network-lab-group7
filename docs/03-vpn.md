# 03 – VPN Site-to-Site

## Tổng Quan

Kết nối VPN giữa **Site 1 + Site 2** và **Site 3** cho phép các mạng nội bộ liên lạc trực tiếp qua đường WAN mà không cần đi qua NAT.

```
Site 1 (192.168.1.0/24) ──┐
                            ├── [R1] ══VPN══ [R3] ── Site 3 (192.168.3.0/24)
Site 2 (192.168.2.0/24) ──┘
```

---

## Cấu Hình IP Cho VPN

### R3 – Site 3
```
interface fa0/0
 ip address 192.168.3.1 255.255.255.0
 no shutdown

interface s0/0/0
 no shutdown
```

### PC14 – Site 3
```
IP:      192.168.3.2
Mask:    255.255.255.0
Gateway: 192.168.3.1
```

---

## Default Routes

### R3 (Site 3) – Route ra Internet/WAN
```
ip route 0.0.0.0 0.0.0.0 s0/0/0
```

### R1 (Site 1+2) – Route ra Internet/WAN, phân phối về EIGRP
```
ip route 0.0.0.0 0.0.0.0 s0/0/1

router eigrp 10
 network 0.0.0.0        ! Đẩy default route cho R2 và Core
```

---

## Lưu Ý Quan Trọng – VPN & NAT

Để traffic VPN (Site 1 ↔ Site 3) **không bị NAT**, cần loại trừ trong ACL của NAT:

### R1 – ACL NAT (loại trừ traffic VPN)
```
access-list 100 deny   ip 192.168.1.0 0.0.0.255 192.168.3.0 0.0.0.255
access-list 100 permit ip 192.168.1.0 0.0.0.255 any
```

### R3 – ACL NAT (loại trừ traffic VPN)
```
access-list 100 deny   ip 192.168.3.0 0.0.0.255 192.168.1.0 0.0.0.255
access-list 100 permit ip 192.168.3.0 0.0.0.255 any
```

> Traffic đến `192.168.3.x` từ `192.168.1.x` (và ngược lại) sẽ bị **deny** trong ACL NAT → không dịch địa chỉ → đi thẳng qua VPN tunnel.

---

## Kiểm Tra

```bash
! Từ PC Site 1 ping sang Site 3
ping 192.168.3.2

! Từ R1
ping 192.168.3.1 source fa0/0

! Kiểm tra route
show ip route
```

---

## Luồng Traffic VPN

```
PC1 (192.168.1.66)
  → Core Switch (inter-VLAN)
  → R1 fa0/0 (10.0.0.1)
  → R1 s0/0/1 → [WAN/Internet]
  → R3 s0/0/0
  → R3 fa0/0 (192.168.3.1)
  → PC14 (192.168.3.2)
```
