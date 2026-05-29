# 07 – Backup Cấu Hình Thiết Bị via TFTP

## Tổng Quan

Toàn bộ cấu hình (running-config) của các thiết bị mạng được lưu về **Server S4** (TFTP Server) tại `192.168.1.197`.

```
[Core / SW1 / SW2 / R1 / R2 / R3]
          │
          │  TFTP (UDP 69)
          ▼
    S4 – TFTP Server
    192.168.1.197
    VLAN 1000
```

---

## Điều Kiện Tiên Quyết

Trước khi backup, các switch cần có **IP management** để liên lạc với TFTP server:

| Thiết Bị | Management IP | VLAN | Default Gateway |
|---|---|---|---|
| Core Switch | 192.168.1.193 | 1000 | 192.168.1.161 |
| SW1 | 192.168.1.164 | 1 | 192.168.1.161 |
| SW2 | 192.168.1.165 | 1 | 192.168.1.161 |

```
! Ví dụ cấu hình IP cho SW1
interface vlan 1
 ip address 192.168.1.164 255.255.255.224
 no shutdown
ip default-gateway 192.168.1.161
```

---

## Quy Trình Backup

### Bước 1 – Khởi động TFTP Service trên S4
Trên Packet Tracer: vào S4 → **Services** → **TFTP** → **On**

### Bước 2 – Lưu cấu hình từng thiết bị

```bash
! Trên mỗi thiết bị cần backup
copy running-config tftp:
  Address or name of remote host []? 192.168.1.197
  Destination filename [device-config]? LABGKGROUP07-<TenThietBi>
```

### Ví Dụ Thực Tế

```
Core# copy running-config tftp:
Address or name of remote host []? 192.168.1.197
Destination filename [switch-confg]? LABGKGROUP07-CORE
Writing running-config....!!
[OK - 2847 bytes]

SW1# copy running-config tftp:
Address or name of remote host []? 192.168.1.197
Destination filename [switch-confg]? LABGKGROUP07-SW1

R1# copy running-config tftp:
Address or name of remote host []? 192.168.1.197
Destination filename [router-confg]? LABGKGROUP07-R1
```

---

## Danh Sách File Backup

| File Trên S4 | Thiết Bị |
|---|---|
| `LABGKGROUP07-CORE` | Core Switch |
| `LABGKGROUP07-SW1` | SW1 |
| `LABGKGROUP07-SW2` | SW2 |
| `LABGKGROUP07-R1` | Router R1 |
| `LABGKGROUP07-R2` | Router R2 |
| `LABGKGROUP07-R3` | Router R3 |

---

## Khôi Phục Cấu Hình (Restore)

```bash
copy tftp: running-config
  Address or name of remote host []? 192.168.1.197
  Source filename []? LABGKGROUP07-CORE
  Destination filename [running-config]?
```

---

## Kiểm Tra

```bash
! Trên thiết bị sau khi backup
show flash:                         ! Xem file local
ping 192.168.1.197                  ! Test kết nối đến TFTP server

! Trên S4 – kiểm tra file đã nhận
! Vào Services → TFTP → xem danh sách file
```
