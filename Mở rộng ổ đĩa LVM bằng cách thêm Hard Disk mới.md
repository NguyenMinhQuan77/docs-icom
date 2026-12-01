# Runbook: Mở rộng ổ đĩa LVM bằng cách thêm Hard Disk mới (VMware + Ubuntu)

Dec 1, 2026 · @Hoang Van Hung

## Mục đích và phạm vi

Runbook này tăng dung lượng phân vùng `/` đang chạy LVM bằng cách thêm một Hard Disk mới trên vSphere và gộp vào Volume Group. Làm online, **không cần reboot**, không gián đoạn dịch vụ.

Áp dụng cho VM Ubuntu trên VMware có `/` nằm trên LVM (dạng `/dev/mapper/<vg>-<lv>`).

Ví dụ thực tế đã làm ngày 01/12/2026 trên `sys-ftp1f`:

| Hạng mục | Trước | Sau |
| --- | --- | --- |
| Ổ đĩa ảo | sda 1T, sdb 300G, sdc 300G | thêm sdd 300G |
| Volume Group | `ubuntu-vg` | `ubuntu-vg` (thêm `/dev/sdd`) |
| `/` (`ubuntu--vg-root--lv`) | 1.6T, dùng 95% | \~1.9T, dùng \~80% |

## Yêu cầu trước khi làm

- [ ] Có quyền **Edit Settings** VM trên vSphere và quyền root trên máy.
- [ ] VM có backup hoặc snapshot gần nhất (xóa snapshot sau khi xong, không để lâu).
- [ ] Datastore còn đủ dung lượng trống cho ổ mới.
- [ ] Ghi lại hiện trạng để đối chiếu:

```bash
df -h /
lsblk
pvs; vgs; lvs
```

Từ kết quả, ghi lại tên **VG** (ví dụ `ubuntu-vg`) và đường dẫn **LV** của `/` (ví dụ `/dev/ubuntu-vg/root-lv`).

## Bước 1: Thêm Hard Disk trên vSphere

1. Chuột phải vào VM, chọn **Edit Settings**.
2. Bấm **Add New Device**, chọn **Hard Disk**. Không chọn *SCSI Controller*: đó là bộ điều khiển, không phải ổ đĩa.
3. Nhập dung lượng (ví dụ **300 GB**).
4. Bấm **OK**. Kiểm tra lại trong Edit Settings đã xuất hiện **Hard disk mới** (ví dụ Hard disk 4).

## Bước 2: Rescan và xác định ổ mới

Hệ điều hành chưa tự thấy ổ mới. Quét lại bus SCSI:

```bash
for h in /sys/class/scsi_host/host*/scan; do echo "- - -" > $h; done
lsblk
```

Ổ mới là dòng có đúng dung lượng vừa thêm, **không có nhánh con** (chưa có partition, chưa thuộc LVM). Ví dụ trên `sys-ftp1f`:

```
sdc   8:32   0  300G  0 disk
└─ubuntu--vg-root--lv  253:1  0  1.6T  0 lvm  /
sdd   8:48   0  300G  0 disk        <-- ổ mới
```

**Chọn nhầm ổ ở bước sau sẽ mất dữ liệu.** Đối chiếu kỹ với danh sách `lsblk` đã ghi ở phần Yêu cầu.

## Bước 3: Gộp vào LVM và mở rộng filesystem

Thay `/dev/sdd`, `ubuntu-vg`, `/dev/ubuntu-vg/root-lv` bằng giá trị thực tế của máy:

```bash
pvcreate /dev/sdd                                   # biến ổ mới thành Physical Volume
vgextend ubuntu-vg /dev/sdd                         # thêm PV vào Volume Group
lvextend -r -l +100%FREE /dev/ubuntu-vg/root-lv     # mở rộng LV và filesystem
```

Tùy chọn `-r` tự chạy `resize2fs` (ext4) hoặc `xfs_growfs` (xfs) ngay sau khi mở rộng LV, nên không cần lệnh resize riêng.

Kết quả mong đợi:

| Lệnh | Thông báo khi thành công |
| --- | --- |
| `pvcreate` | `Physical volume "/dev/sdd" successfully created.` |
| `vgextend` | `Volume group "ubuntu-vg" successfully extended` |
| `lvextend -r` | `Logical volume ubuntu-vg/root-lv successfully resized.` rồi thông báo resize filesystem |

## Bước 4: Kiểm tra kết quả

```bash
df -h /          # dung lượng / tăng thêm đúng bằng ổ mới
lsblk            # ổ mới đã có nhánh con <vg>-<lv>
vgs              # VFree về 0 (đã dùng hết phần mới)
```

Nếu đã tạo snapshot trước khi làm, xóa snapshot trên vSphere sau khi xác nhận hệ thống chạy ổn định.

## Xử lý sự cố thường gặp

| Hiện tượng | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| `lsblk` không thấy ổ mới | Chưa bấm OK trên vSphere, hoặc chưa rescan | Kiểm tra Edit Settings có Hard disk mới; chạy lại lệnh rescan ở Bước 2 |
| Đã thêm nhầm *SCSI Controller* | Chọn sai mục trong Add New Device | Gỡ controller thừa (nếu chưa gắn ổ nào), thêm lại bằng **Hard Disk** |
| `pvcreate` báo `device is partitioned` hoặc `excluded by a filter` | Ổ có partition hoặc chữ ký cũ | Kiểm tra lại đúng ổ chưa. Nếu chắc chắn là ổ mới, xóa chữ ký bằng `wipefs -a /dev/sdX` |
| `vgextend` báo không tìm thấy VG | Sai tên VG | Xem lại tên bằng `vgs` |
| `df` chưa tăng sau `lvextend` | Quên tùy chọn `-r` | Chạy `resize2fs /dev/<vg>/<lv>` (ext4) hoặc `xfs_growfs /` (xfs) |

## Lưu ý và khuyến nghị

- **Rủi ro khi trải nhiều ổ:** sau mỗi lần thêm ổ, `/` nằm trên nhiều ổ ảo hơn. Một ổ hỏng là mất cả filesystem, nên VM phải có backup định kỳ.
- **Cách gọn hơn cho lần sau:** tăng dung lượng một ổ đang có trên vSphere thay vì thêm ổ mới. Nếu PV nằm trên partition thì chạy `growpart /dev/sdX <số partition>` rồi `pvresize`, còn nếu PV là cả ổ thì chỉ cần `pvresize /dev/sdX`. Cuối cùng chạy `lvextend -r -l +100%FREE` như Bước 3.
- **Giải quyết tận gốc:** với máy FTP, thêm ổ chỉ giải quyết được tạm thời. Tìm thư mục chiếm dung lượng bằng `du -xh --max-depth=2 / | sort -h | tail -20` và đặt chính sách xóa hoặc lưu trữ file cũ.
- **Không cần reboot:** toàn bộ quy trình làm online. Nếu `lsblk` vẫn không thấy ổ sau khi rescan, kiểm tra lại vSphere trước khi nghĩ tới reboot.
