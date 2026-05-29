# 05 – DHCP Configuration

## Site 1 – Server DHCP + Relay Agent

### Kiến Trúc
```
PC (DHCP Discover broadcast)
  → Core Switch VLAN SVI
  → ip helper-address → S3 (192.168.1.196)  ← DHCP Server
  → S3 phản hồi DHCP Offer
  → Core forward về PC
```

### Cấu Hình S3 – DHCP Server (4 Pool)

```
! Pool Hành Chánh – VLAN 10
ip dhcp pool HanhChanh
 network 192.168.1.64 255.255.255.192
 default-router 192.168.1.65

! Pool Kinh Doanh – VLAN 20
ip dhcp pool KinhDoanh
 network 192.168.1.128 255.255.255.224
 default-router 192.168.1.129

! Pool Giáo Dục – VLAN 30
ip dhcp pool GD
 network 192.168.1.48 255.255.255.240
 default-router 192.168.1.49

! Pool IT – VLAN 1
ip dhcp pool IT
 network 192.168.1.160 255.255.255.224
 default-router 192.168.1.161
```

### Cấu Hình Core Switch – DHCP Relay Agent

Vì S3 nằm ở VLAN 1000, các PC ở VLAN khác không thể gửi broadcast đến trực tiếp → Core dùng `ip helper-address` để chuyển tiếp.

```
interface vlan 1
 ip helper-address 192.168.1.196

interface vlan 10
 ip helper-address 192.168.1.196

interface vlan 20
 ip helper-address 192.168.1.196

interface vlan 30
 ip helper-address 192.168.1.196
```

---

## Site 2 – R2 làm DHCP Server

### Cấu Hình R2 (3 Pool)

```
ip dhcp pool HANHCHANH
 network 192.168.2.64 255.255.255.192
 default-router 192.168.2.65

ip dhcp pool KINHDOANH
 network 192.168.2.128 255.255.255.224
 default-router 192.168.2.129

ip dhcp pool IT
 network 192.168.2.160 255.255.255.224
 default-router 192.168.2.161
```

> R2 vừa làm gateway (Router-on-a-Stick) vừa làm DHCP Server cho cả 3 VLAN của Site 2. Vì R2 kết nối trực tiếp với SW3, không cần helper-address.

---

## Kiểm Tra

```bash
! Trên DHCP Server (S3) hoặc R2
show ip dhcp pool
show ip dhcp binding
show ip dhcp conflict

! Trên Core (kiểm tra relay)
show running-config | include ip helper-address

! Trên PC – kiểm tra IP nhận được
ipconfig       (Windows)
```

### Output Mẫu – `show ip dhcp binding`
```
IP address      Client-ID               Lease expiration   Type
192.168.1.66    0100.50ab.cd01.23       --                 Automatic
192.168.1.130   0100.50ab.cd04.56       --                 Automatic
192.168.2.66    0100.50ab.cd07.89       --                 Automatic
```
