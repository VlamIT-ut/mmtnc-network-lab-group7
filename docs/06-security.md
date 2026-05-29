# 06 – Security: ACL, PPP-CHAP, Port Security

## Access Control Lists (ACL)

### ACL 101 – Cấm Hành Chánh truy cập Yahoo (`8.8.8.2:80`)

**Loại:** Extended ACL (lọc theo IP nguồn, IP đích, port)  
**Áp dụng:** Interface VLAN 10, chiều **IN** (traffic từ PC vào Core)

```
access-list 101 deny   tcp any host 8.8.8.2 eq 80
access-list 101 permit ip  any any

interface vlan 10
 ip access-group 101 in
```

**Giải thích:**
- `deny tcp any host 8.8.8.2 eq 80` — cấm bất kỳ host nào trong VLAN 10 gửi TCP đến `8.8.8.2` port 80
- `permit ip any any` — cho phép tất cả traffic còn lại

---

### ACL 1 – Cấm Google (`8.8.8.8`) truy cập Server Farm

**Loại:** Standard ACL (chỉ lọc theo IP nguồn)  
**Áp dụng:** Interface VLAN 1000, chiều **OUT** (traffic ra khỏi Server Farm)

```
access-list 1 deny   8.8.8.8
access-list 1 permit any

interface vlan 1000
 ip access-group 1 out
```

**Giải thích:**
- Standard ACL đặt gần **đích** (VLAN 1000 – OUT) để không ảnh hưởng routing
- `deny 8.8.8.8` — chặn IP Google
- `permit any` — cho phép mọi IP khác

---

### Tóm Tắt ACL

| ACL | Loại | Rule | Interface | Hướng | Mục Đích |
|---|---|---|---|---|---|
| 101 | Extended | deny tcp any → 8.8.8.2:80 | VLAN 10 | IN | Cấm HC truy cập Yahoo |
| 100 | Extended | deny Site1 ↔ Site3 | fa0/0, s0/0/0 | — | Loại trừ VPN khỏi NAT |
| 1 | Standard | deny 8.8.8.8 | VLAN 1000 | OUT | Cấm Google vào Server Farm |

---

## PPP-CHAP Authentication (R1 ↔ R2)

### Nguyên Lý
CHAP (Challenge Handshake Authentication Protocol) xác thực hai chiều giữa R1 và R2 trên đường serial, ngăn thiết bị lạ kết nối vào WAN.

```
R1 ──── PPP/CHAP ──── R2
  username R2 pw cisco    username R1 pw cisco
```

### Cấu Hình R1
```
username R2 password cisco

interface s0/0/0
 encapsulation ppp
 ppp authentication chap
```

### Cấu Hình R2
```
username R1 password cisco

interface s0/0/0
 encapsulation ppp
 ppp authentication chap
```

> **Lưu ý:** Username phải khớp với **hostname của đầu kia**, password phải **giống nhau** ở cả 2 router.

### Kiểm Tra
```bash
show running-config | include username
debug ppp authentication
show interfaces s0/0/0    ! Trạng thái phải là "up/up"
```

---

## Port Security

### Mục Tiêu
- Giới hạn mỗi port chỉ cho phép **1 địa chỉ MAC**
- Tự động **shutdown port không sử dụng**
- Bật **PortFast** trên các access port

### Cấu Hình Chung (áp dụng cho SW1, SW2, SW3)

```
! Trên các port có kết nối PC
interface range fa0/X-Y
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 spanning-tree portfast

! Shutdown port không sử dụng
interface range fa0/A-B
 shutdown
```

### Chi Tiết Từng Switch

#### SW1
| Port Range | Trạng Thái | VLAN |
|---|---|---|
| fa0/1-5 | Active + Port Security | 10 |
| fa0/6-10 | Active + Port Security | 20 |
| fa0/11-15 | Active + Port Security | 30 |
| fa0/16-24 | **Shutdown** | — |

#### SW2
| Port Range | Trạng Thái | VLAN |
|---|---|---|
| fa0/1-10 | Active + Port Security | 10 |
| fa0/11-15 | Active + Port Security | 20 |
| fa0/16-18 | Active + Port Security | 30 |
| fa0/19-24 | **Shutdown** | — |

#### SW3
| Port Range | Trạng Thái | VLAN |
|---|---|---|
| fa0/1-10 | Active + Port Security | 10 |
| fa0/11-15 | Active + Port Security | 20 |
| fa0/16 | Active + Port Security | 1 |
| fa0/17-23 | **Shutdown** | — |
| fa0/24 | Trunk | — |

### Violation Modes

| Mode | Hành Động Khi Vi Phạm |
|---|---|
| `protect` | Drop frame, không log, không shutdown |
| `restrict` | Drop frame + ghi log + tăng counter ✅ |
| `shutdown` | Đưa port về err-disabled |

> Dự án dùng `restrict` – vừa block vừa ghi log để theo dõi.

### Kiểm Tra
```bash
show port-security
show port-security interface fa0/1
show port-security address
```
