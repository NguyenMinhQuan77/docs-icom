# Tài liệu quản trị cụm MariaDB HA (194 – 195)

Cập nhật: 20/11/2026

## 1. Tổng quan

Cụm gồm 2 node MariaDB **replicate hai chiều** (master–master) và **Keepalived active–passive**: node nào giữ VIP `10.38.218.196` thì nhận ghi, node còn lại ở chế độ chỉ đọc và đồng bộ liên tục. Node đang giữ VIP chết thì node kia tự nhận VIP và mở ghi sau khoảng 6 giây.

| Thành phần | Giá trị |
| --- | --- |
| Node 1 | `10.38.218.194` · hostname `MariaDB-Master` · `server_id = 1` · priority 100 |
| Node 2 | `10.38.218.195` · hostname `MariaDB-Slave` · `server_id = 2` · priority 90 |
| VIP | `10.38.218.196` (interface `ens7`) — ứng dụng **chỉ kết nối qua VIP** |
| MariaDB | 10.6.23, Ubuntu 22.04, replication GTID qua SSL |
| Redis | Chạy cùng 2 node, master đi theo VIP (Keepalived điều khiển chung) |
| Giờ hệ thống | UTC (giờ Việt Nam = UTC + 7) |

**Nguyên tắc vận hành:**

1. Mọi thao tác ghi (ứng dụng, tạo schema, tạo user, GRANT) làm trên **node đang giữ VIP**; replication tự đưa sang node kia.
2. Node khởi động lên luôn ở `read_only = 1`; chỉ Keepalived mở ghi khi node đó nhận VIP.
3. Node chết rồi bật lại **không tự giành lại VIP** (`nopreempt`), tránh nhận ghi khi chưa đồng bộ xong.
4. Ứng dụng dùng user thường (không có quyền SUPER), vì user có SUPER ghi được cả vào node `read_only`.

## 2. Sơ đồ kiến trúc

```
                 Ứng dụng (CMS, API) trên 194 và 195
                                 │
                                 ▼
                    ┌──────────────────────────┐
                    │    VIP 10.38.218.196     │
                    │  3306 MariaDB · 6379 Redis│
                    └────────────┬─────────────┘
                 đang giữ VIP    │      khi node kia chết
               ┌─────────────────┴ ─ ─ ─ ─ ─ ─ ─ ─ ┐
               ▼                                   ▼
┌──────────────────────────────┐   ┌──────────────────────────────┐
│ 194 · MariaDB-Master         │   │ 195 · MariaDB-Slave          │
│ priority 100 · server_id 1   │   │ priority 90 · server_id 2    │
│                              │   │                              │
│ MariaDB read_only = 0  ◄─────┼───┼────►  MariaDB read_only = 1  │
│                     GTID 2 chiều                                │
│ Redis master  ─ ─ ─ ─ ─ ─ ─ ─┼───┼─ ─ ►  Redis replica          │
│                     1 chiều                                     │
│ keepalived: MASTER           │   │ keepalived: BACKUP           │
│                              │   │ backup 02:00 (giờ VN)        │
└──────────────────────────────┘   └──────────────────────────────┘

Keepalived 2 node gửi VRRP unicast cho nhau (giao thức 112,
virtual_router_id 61), cả 2 đều state BACKUP + nopreempt.
```

MariaDB replicate hai chiều nên node nào cũng có đủ dữ liệu; Redis chỉ replicate một chiều từ node giữ VIP sang node kia, và đổi chiều khi VIP chuyển.

## 3. Thành phần và file cấu hình

| Thành phần | File | Nội dung chính |
| --- | --- | --- |
| MariaDB | `/etc/mysql/mariadb.conf.d/50-server.cnf` | `server_id`, `log_bin`, `log_slave_updates`, `binlog_format=ROW`, `auto_increment_increment=2` / `offset` 1 hoặc 2, `read_only=1`, `skip-name-resolve=1`, SSL |
| systemd MariaDB | `/etc/systemd/system/mariadb.service.d/override.conf` | `Type=simple`, `TimeoutStartSec=120`, bỏ `debian-start` (tránh systemd tự tắt DB sau 15 phút) |
| Chứng chỉ SSL | `/etc/mysql/ssl/` | `ca-cert.pem` (CA `Company-DB-CA`), `replica-cert.pem` / `replica-key.pem` dùng cho replication |
| Mã hoá at-rest | `/etc/mysql/encryption/` | Khóa mã hoá dữ liệu — mất là không đọc được datadir |
| Keepalived | `/etc/keepalived/keepalived.conf` | `VI_DB`, `virtual_router_id 61`, `state BACKUP` + `nopreempt`, unicast tới node kia, VIP `10.38.218.196/32` |
| Script kiểm tra | `/etc/keepalived/check_mariadb.sh`, `check_redis.sh` | Chạy mỗi 2s; fail 3 lần liên tiếp → node vào FAULT, nhả VIP |
| Script đổi vai trò | `/etc/keepalived/notify.sh` | Nhận VIP: Redis `REPLICAOF NO ONE`, MariaDB `read_only=0`. Mất VIP: ngược lại |
| Log Keepalived | `/var/log/keepalived-ha.log` | Mỗi lần đổi trạng thái MASTER / BACKUP / FAULT |
| Redis | `/etc/redis/redis.conf` | `bind 127.0.0.1 <IP node> 10.38.218.196`, `requirepass`, `masterauth`, `appendonly yes` |
| Kernel | `/etc/sysctl.d/99-vip.conf` | `net.ipv4.ip_nonlocal_bind = 1` (cho Redis bind VIP khi chưa giữ VIP) |
| Tường lửa | chain `ICPASS-IN` (iptables) | Giữa 2 node mở: 22, 3306, 6379, giao thức 112 (VRRP) |
| Hạ tầng | OpenStack port của 2 VM | **allowed-address-pairs `10.38.218.196`** trên cả 2 port; security group mở giao thức 112 |

**User replication:** `repl@'10.38.218.%'`, `REQUIRE ISSUER '/CN=Company-DB-CA'`, tạo riêng trên từng node (mật khẩu lưu trong `CHANGE MASTER` của node kia). Server bật plugin `simple_password_check`: mật khẩu tối thiểu 8 ký tự, có hoa, thường, số, ký tự đặc biệt.

## 4. Cơ chế tự chuyển (failover)

```
 ┌─────────────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
 │ 1. Node giữ VIP chết│───►│ 2. Phát hiện        │───►│ 3. Node kia lên     │
 │ tắt máy, DB hoặc    │    │ mất VRRP 3s /       │    │    MASTER           │
 │ Redis lỗi           │    │ script fail 6s      │    │ gắn VIP vào ens7    │
 └─────────────────────┘    └─────────────────────┘    └──────────┬──────────┘
                                                                  ▼
 ┌─────────────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
 │ 6. Ứng dụng ghi lại │◄───│ 5. Chờ relay log    │◄───│ 4. notify.sh MASTER │
 │ tự kết nối lại      │    │ tối đa 30s, rồi     │    │ Redis REPLICAOF     │
 │ qua VIP             │    │ read_only = 0       │    │ NO ONE              │
 └──────────┬──────────┘    └─────────────────────┘    └─────────────────────┘
            ▼
 ┌─────────────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
 │ 7. Node cũ bật lại  │───►│ 8. Đứng BACKUP      │───►│ 9. Tự đồng bộ       │
 │ read_only = 1 khi   │    │ nopreempt: không    │    │ GTID + Redis        │
 │ khởi động           │    │ giành VIP           │    │ replica kéo bù      │
 └─────────────────────┘    └─────────────────────┘    └─────────────────────┘

 Gián đoạn thực tế với ứng dụng: khoảng 5–10 giây (bước 1 đến 6).
```

Node bị coi là chết khi tắt máy hoặc khi `check_mariadb.sh` / `check_redis.sh` fail 3 lần liên tiếp. Vì `nopreempt`, node cũ bật lại luôn làm dự phòng; muốn VIP về node cũ thì chuyển chủ động theo mục 6.1.

| Tình huống | VIP chuyển? |
| --- | --- |
| Tắt máy / mất mạng node giữ VIP | Có, sau ~3 giây |
| MariaDB hoặc Redis trên node giữ VIP chết | Có, sau ~6 giây (node vào FAULT) |
| Node dự phòng chết | Không, hệ thống chạy bình thường |
| Node cũ bật lại | Không (nopreempt) |
| Cả 2 khởi động cùng lúc | 194 nhận VIP (priority cao hơn) |

## 5. Kiểm tra sức khỏe hằng ngày

Chạy trên **cả 2 node**. Cụm khỏe khi: VIP chỉ nằm trên 1 node, node giữ VIP `read_only=0`, node kia `read_only=1`, replication 2 chiều `Yes / Yes / 0`, GTID 2 node giống nhau.

```bash
# 1. Ai đang giữ VIP (chỉ được có trên 1 node)
ip a show ens7 | grep 196

# 2. Dịch vụ
systemctl is-active mariadb redis-server keepalived

# 3. Vai trò MariaDB
mariadb -e "SELECT @@hostname, @@read_only, @@gtid_current_pos;"

# 4. Replication (chiều node kia -> node này)
mariadb -e "SHOW SLAVE STATUS\G" | grep -E 'Master_Host|Slave_IO_Running|Slave_SQL_Running|Seconds_Behind|Last_.*Error'

# 5. Script kiểm tra của Keepalived (phải ra 0)
/etc/keepalived/check_mariadb.sh; echo "mariadb=$?"
/etc/keepalived/check_redis.sh;   echo "redis=$?"

# 6. Redis
REDISCLI_AUTH='<redis_pass>' redis-cli info replication | grep -E 'role|connected_slaves|master_link_status'

# 7. Lịch sử đổi trạng thái
tail -5 /var/log/keepalived-ha.log
```

| Dấu hiệu bất thường | Ý nghĩa |
| --- | --- |
| VIP xuất hiện trên cả 2 node | Split-brain: 2 node không nghe VRRP của nhau (tường lửa / security group). Xử lý ngay |
| Không node nào có VIP | Cả 2 ở FAULT: một script kiểm tra fail trên cả 2 node |
| `Slave_IO_Running: Connecting` | Không kết nối được node kia (node tắt, sai mật khẩu, SSL, tường lửa) |
| `Slave_SQL_Running: No` + `Last_SQL_Error` | Replication dừng vì lỗi dữ liệu, phải xử lý tay |
| `Seconds_Behind_Master` tăng dần | Node phụ đồng bộ chậm, không nên chuyển VIP lúc này |

## 6. Thao tác vận hành thường gặp

### 6.1. Chuyển VIP chủ động (bảo trì, đưa VIP về 194)

Chỉ làm khi node nhận VIP đã đồng bộ xong.

1. Trên node **sẽ nhận VIP**: `SHOW SLAVE STATUS\G` phải là `Yes / Yes / 0`; Redis `master_link_status:up`.
2. Trên node **đang giữ VIP**: `systemctl restart keepalived`.
3. Kiểm tra: `ip a show ens7 | grep 196` trên node mới, `SELECT @@read_only` ra `0`.

Ứng dụng gián đoạn vài giây, làm vào giờ thấp điểm.

### 6.2. Bảo trì một node (vá OS, reboot)

1. Nếu node cần bảo trì đang giữ VIP, chuyển VIP sang node kia theo 6.1.
2. Trên node bảo trì: `systemctl stop keepalived` rồi làm việc cần làm.
3. Xong: `systemctl start keepalived`, kiểm tra replication bắt kịp theo mục 5.

### 6.3. Đưa node chết quay lại

1. Bật máy; MariaDB, Redis, Keepalived tự chạy (đã `enabled`).
2. Node lên ở BACKUP, `read_only=1`, Redis làm replica của node đang giữ VIP.
3. Kiểm tra replication theo mục 5 cho đến khi `Seconds_Behind_Master = 0` và GTID 2 node giống nhau.

### 6.4. Tạo schema và cấp quyền cho ứng dụng

Chạy trên **node đang giữ VIP** (không dùng `sql_log_bin=0`, để lệnh sang node kia):

```sql
CREATE DATABASE IF NOT EXISTS `ten-schema` CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'app_user'@'10.38.218.%' IDENTIFIED BY '<MậtKhẩuMạnh>';
CREATE USER 'app_user'@'localhost'   IDENTIFIED BY '<MậtKhẩuMạnh>';
GRANT ALL PRIVILEGES ON `ten-schema`.* TO 'app_user'@'10.38.218.%';
GRANT ALL PRIVILEGES ON `ten-schema`.* TO 'app_user'@'localhost';
FLUSH PRIVILEGES;
```

Không cấp `ALL ON *.*` hay `SUPER` cho user ứng dụng. Tên có dấu `-` phải bọc backtick.

### 6.5. Cấu hình ứng dụng kết nối qua VIP

```
jdbc:mysql://10.38.218.196:3306/<schema>?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Saigon&connectTimeout=3000&socketTimeout=60000&tcpKeepAlive=true
```

Hikari: `connection-timeout: 5000`, `keepalive-time: 30000`, `max-lifetime: 300000`, `initialization-fail-timeout: -1`. Redis cũng trỏ `10.38.218.196:6379` với `timeout` 3s. Không dùng `127.0.0.1`: node phụ đang `read_only` và Redis là replica.

### 6.6. Đổi mật khẩu Redis

Cập nhật đồng bộ cả 4 chỗ: `requirepass` + `masterauth` trong `redis.conf` (2 node), `check_redis.sh`, `notify.sh` (2 node), cấu hình Redis của ứng dụng.

## 7. Xử lý sự cố đã gặp

| Triệu chứng | Nguyên nhân | Xử lý |
| --- | --- | --- |
| Tắt node giữ VIP, node kia **không nhận VIP** | Node kia đang FAULT: `check_mariadb.sh` hoặc `check_redis.sh` fail | Chạy 2 script, xem `exit`. Thường do Redis không listen `127.0.0.1` hoặc MariaDB không chạy |
| MariaDB `activating (start)` rồi bị tắt sau 15 phút | systemd không nhận tín hiệu READY từ `mariadbd` | Đã xử lý bằng `override.conf` (`Type=simple`). Kiểm tra `systemctl show mariadb -p Type` |
| Log MariaDB: `could not be resolved: Temporary failure in name resolution` | Không có DNS, MariaDB tra ngược IP | `skip-name-resolve = 1` trong `[mysqld]`; thêm 2 node vào `/etc/hosts` |
| Ứng dụng: `Access denied for user ...@'MariaDB-Slave'` | MariaDB tìm user theo hostname thay vì IP | `skip-name-resolve`; user phải có host `10.38.218.%` |
| Node không giữ VIP: `Can't connect ... 10.38.218.196 (115)`, `Destination Host Unreachable` | OpenStack chặn ARP của VIP trên port chưa khai báo | Thêm allowed-address-pairs `10.38.218.196` cho port cả 2 VM |
| `redis-cli -h 10.38.218.196` báo `Connection refused` | Redis trên node giữ VIP chưa bind VIP | `ip_nonlocal_bind=1` + `bind 127.0.0.1 <IP node> 10.38.218.196`, restart Redis |
| Ghi Redis báo `READONLY` sau failover | Redis node mới chưa lên master (notify chưa chạy) | Khẩn cấp: `redis-cli REPLICAOF NO ONE` trên node giữ VIP; kiểm tra `notify.sh` |
| Replication `1045 Access denied` | Sai mật khẩu `repl` hoặc thiếu cert client | So hash `PASSWORD()` với `mysql.user`; dùng `MASTER_SSL_CERT/KEY` do `Company-DB-CA` ký |
| Replication `1236 ... GTID not in master's binlog` | Binlog node nguồn thiếu GTID | Trên node nguồn: `RESET MASTER; SET GLOBAL gtid_binlog_state='<GTID>';` (chỉ khi binlog trống và đã đồng bộ) |
| `Slave_SQL_Running: No`, lỗi trùng khóa | Ghi trực tiếp vào node không giữ VIP, hoặc node cũ nhận ghi khi chưa sync | **Không** cho node lỗi nhận VIP (`systemctl stop keepalived`). Sửa dữ liệu hoặc dựng lại node từ backup của node đang chạy |
| VIP trên cả 2 node | 2 node không nhận được VRRP của nhau | Kiểm tra `tcpdump -ni ens7 vrrp`, rule giao thức 112 trong `ICPASS-IN`, security group. Tạm thời `systemctl stop keepalived` trên node ít dữ liệu mới hơn |
| `ufw status`: `problem running ip6tables` | ufw không nạp được rule IPv6 sau reboot | `IPV6=no` trong `/etc/default/ufw`, `ufw reload` |

**Lệnh chẩn đoán nhanh:**

```bash
journalctl -u keepalived -n 50 --no-pager | grep -iE 'state|fault|script'
tail -50 /var/log/mysql/error.log
journalctl -k --since "10 min ago" | grep ICPASS-DROP     # gói bị tường lửa chặn
tcpdump -ni ens7 vrrp -c 5                                 # nguồn VRRP
```

## 8. Sao lưu và lưu ý quan trọng

**Sao lưu:** script trên 195 chạy full backup (mariabackup → zstd → AES-256) lúc 02:00 giờ Việt Nam (cron `0 19 * * *` UTC), lưu `/sysadmin/backup/mysql`, giữ 180 ngày. Máy Jump `10.38.223.82` kéo về lúc 06:00 giờ Việt Nam (cron `0 23 * * *` UTC), kiểm tra SHA-256, giữ 365 ngày.

| Kiểm tra | Lệnh |
| --- | --- |
| Bản mới nhất trên 195 | `ls /sysadmin/backup/mysql \| tail -1` và `tail -3 $(ls -t /sysadmin/logs/mysql_backup_*.log \| head -1)` |
| Bản mới nhất trên 82 | `ls /sysadmin/backup/mysql \| tail -1` và log `pull_mysql_backup_*.log` |

**Lưu ý bắt buộc:**

- Khóa `/root/.backup_key` (giải mã backup) và thư mục `/etc/mysql/encryption/` (giải mã dữ liệu at-rest) phải có bản cất riêng ngoài 2 node. Mất là không khôi phục được.
- Không bỏ `nopreempt` trong `keepalived.conf`: node vừa bật sẽ giành VIP khi chưa đồng bộ, có thể mất dữ liệu Redis và hỏng replication MariaDB.
- Không ghi trực tiếp vào node không giữ VIP bằng user có quyền SUPER/root.
- Replication là bất đồng bộ: node giữ VIP chết đột ngột có thể mất vài giao dịch cuối chưa sang node kia.
- Tắt cả 2 node cùng lúc: bật lại **node giữ VIP cuối cùng** trước (node có dữ liệu mới nhất).
- Server chạy giờ UTC: khi đọc log hoặc đặt cron nhớ cộng/trừ 7 giờ.
- Mọi thay đổi cấu hình (MariaDB, Redis, Keepalived, tường lửa) phải làm giống nhau trên cả 2 node, chỉ khác các giá trị riêng: `server_id`, `auto_increment_offset`, `router_id`, `priority`, `unicast_src_ip`, `unicast_peer`, IP trong `bind`, `PEER` trong `notify.sh`.