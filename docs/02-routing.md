# 02 – EIGRP Routing Design

## Tổng Quan

Hệ thống sử dụng **EIGRP AS 10** để trao đổi thông tin định tuyến giữa 3 thiết bị: Core Switch, R1, R2.

```
      [Core Switch]
      192.168.1.0/24
      10.0.0.2/8
           │
      (10.0.0.0/8)
           │
          [R1] ──── (20.0.0.0/8) ──── [R2]
      192.168.1.0       20.0.0.x    192.168.2.0/24
      10.0.0.1/8                    20.0.0.2/8
      20.0.0.1/8
```

---

## Cấu Hình EIGRP Từng Thiết Bị

### Core Switch
```
router eigrp 10
 network 10.0.0.0       ! Link to R1
 network 192.168.1.0    ! Site 1 LAN
 no auto-summary
```

### R1 (WAN Hub)
```
router eigrp 10
 network 10.0.0.0       ! Link to Core
 network 20.0.0.0       ! Link to R2
 network 192.168.1.0    ! Site 1 summary
 network 0.0.0.0        ! Redistribute default route → R2, Core
 no auto-summary
```

### R2
```
router eigrp 10
 network 20.0.0.0       ! Link to R1
 network 192.168.2.0    ! Site 2 LAN
 no auto-summary
```

---

## Default Route & Phân Phối

R1 giữ vai trò **default gateway cho toàn hệ thống**:

```
R1(config)# ip route 0.0.0.0 0.0.0.0 s0/0/1       ! Default route → Internet
R1(config)# router eigrp 10
R1(config-router)# network 0.0.0.0                 ! Phân phối default route cho R2 và Core
```

Nhờ đó, R2 và Core **tự động học** default route từ R1 qua EIGRP mà không cần cấu hình thủ công.

---

## Bảng Routing Kỳ Vọng

### Core Switch – `show ip route`
```
C    10.0.0.0/8         → fa0/24 (connected)
C    192.168.1.0/24     → các VLAN SVI (connected)
D    20.0.0.0/8         → 10.0.0.1 via R1
D    192.168.2.0/24     → 10.0.0.1 via R1
D*   0.0.0.0/0          → 10.0.0.1 via R1
```

### R1 – `show ip route`
```
C    10.0.0.0/8         → fa0/0 (connected)
C    20.0.0.0/8         → s0/0/0 (connected)
C    200.0.0.0/8        → s0/0/1 (connected)
D    192.168.1.0/24     → 10.0.0.2 via Core
D    192.168.2.0/24     → 20.0.0.2 via R2
S*   0.0.0.0/0          → s0/0/1
```

### R2 – `show ip route`
```
C    20.0.0.0/8         → s0/0/0 (connected)
C    192.168.2.0/24     → fa0/0 (connected)
D    10.0.0.0/8         → 20.0.0.1 via R1
D    192.168.1.0/24     → 20.0.0.1 via R1
D*   0.0.0.0/0          → 20.0.0.1 via R1
```

---

## Kiểm Tra

```bash
show ip eigrp neighbors        ! Xác nhận neighbor adjacency
show ip route eigrp            ! Xem route học qua EIGRP
show ip eigrp topology         ! Topology table
ping 192.168.2.65              ! Site 1 → Site 2 gateway
ping 192.168.1.65 source fa0/0 ! R2 → Site 1
```
