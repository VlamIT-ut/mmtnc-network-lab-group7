# 04 – NAT Dynamic (PAT) & Static

## Tổng Quan

| Loại NAT | Thiết Bị | Mục Đích |
|---|---|---|
| Dynamic PAT (Overload) | R1 | Site 1 truy cập Internet |
| Dynamic PAT (Overload) | R3 | Site 3 truy cập Internet |
| Static TCP Port 80 | R1 | Internet truy cập Web Server nội bộ |

---

## NAT Dynamic PAT – Site 1 (R1)

### Nguyên Tắc
Nhiều IP nội bộ (`192.168.1.0/24`) được dịch thành **một IP public** (`200.0.0.6`) phân biệt qua port number.

### ACL – Chỉ định traffic được NAT
```
! Loại trừ traffic VPN (Site1 ↔ Site3)
access-list 100 deny   ip 192.168.1.0 0.0.0.255 192.168.3.0 0.0.0.255
! Cho phép phần còn lại đi Internet
access-list 100 permit ip 192.168.1.0 0.0.0.255 any
```

### NAT Rule
```
ip nat inside source list 100 interface s0/0/1 overload
```

### Gán Inside / Outside
```
interface fa0/0       ! Link to Core
 ip nat inside

interface s0/0/0      ! Link to R2
 ip nat inside

interface s0/0/1      ! Link to Internet
 ip nat outside
```

---

## NAT Dynamic PAT – Site 3 (R3)

### ACL
```
access-list 100 deny   ip 192.168.3.0 0.0.0.255 192.168.1.0 0.0.0.255
access-list 100 permit ip 192.168.3.0 0.0.0.255 any
```

### NAT Rule
```
ip nat inside source list 100 interface s0/0/0 overload
```

### Gán Inside / Outside
```
interface fa0/0
 ip nat inside

interface s0/0/0
 ip nat outside
```

---

## NAT Static – Web Server (R1)

### Yêu Cầu
Cho phép người dùng Internet truy cập Web Server nội bộ tại `192.168.1.194:80` thông qua IP public `200.0.0.6:80`.

### Cấu Hình
```
ip nat inside source static tcp 192.168.1.194 80 200.0.0.6 80
```

### Luồng Traffic
```
Internet User → 200.0.0.6:80
  → R1 NAT Static lookup
  → Forward → 192.168.1.194:80 (S1 – Web Server)
```

---

## Kiểm Tra

```bash
! Xem bảng NAT translation
show ip nat translations

! Xem thống kê NAT
show ip nat statistics

! Test từ PC nội bộ
ping 8.8.8.8

! Test NAT Static (từ PC bên ngoài)
! Browser: http://200.0.0.6  → phải hiện trang web của S1
```

### Output Mẫu – `show ip nat translations`
```
Pro  Inside global     Inside local        Outside local    Outside global
tcp  200.0.0.6:80      192.168.1.194:80    ---              ---
tcp  200.0.0.6:1025    192.168.1.66:1025   8.8.8.1:80       8.8.8.1:80
tcp  200.0.0.6:1026    192.168.1.130:1026  8.8.8.1:80       8.8.8.1:80
```
