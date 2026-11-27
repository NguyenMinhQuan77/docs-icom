# Khôi phục quyền truy cập VM Ubuntu qua GRUB (vSphere)

Dùng khi **quên mật khẩu**, **tài khoản bị khóa**, hoặc **SSH bị chặn** mà không còn đăng nhập được vào VM.
Ý tưởng: khởi động VM vào shell root qua GRUB (`init=/bin/bash`), sửa user/mật khẩu/cấu hình SSH, rồi khởi động lại bình thường.

> ⚠️ VM sẽ bị **reboot** → báo team trước nếu là máy production hoặc node Kubernetes.

---

## 1. Chuẩn bị trên vSphere

1. Chọn VM → **ACTIONS → Edit Settings → VM Options → Boot Options**, chọn một trong hai:
   - Tick **"During the next boot, force entry into the BIOS/EFI setup screen"** (khuyến nghị), hoặc
   - Đặt **Boot Delay = 5000** ms.
2. Bấm **OK**.
3. Mở **Launch Remote Console** (ổn định hơn Web Console khi bấm phím lúc boot).

## 2. Khởi động lại và vào menu GRUB

1. Trong console: bấm **Send Ctrl+Alt+Del** (hoặc **ACTIONS → Power → Restart Guest OS / Reset**).
2. **Click vào màn hình console** để bàn phím gõ vào được VM.
3. Vào menu GRUB:
   - Nếu dùng *force BIOS setup*: tại màn hình BIOS bấm **F10 → Yes → Enter**, rồi **giữ chặt Shift** ngay.
   - Nếu dùng *Boot Delay*: đợi logo VMware biến mất rồi **giữ Shift** (VM BIOS) hoặc bấm **Esc 1 lần** (VM UEFI).

| Gặp màn hình | Xử lý |
|---|---|
| Logo VMware, dòng *"Press F2 to enter SETUP… ESC for Boot Menu"* | **Không bấm Esc** ở đây, đợi qua rồi giữ Shift |
| **Boot Menu** của BIOS (Removable / Hard Drive / CD-ROM…) | Chọn **Hard Drive** → Enter → **giữ Shift** ngay |
| Dấu nhắc `grub>` | Gõ `normal` → Enter, rồi bấm Esc 1 lần |
| **Recovery Menu** (khung tím, đòi mật khẩu root) | Không dùng được → Send Ctrl+Alt+Del và làm lại |
| Máy boot thẳng vào `login:` | Lỡ menu → restart và làm lại |
| Bấm `e` bị hỏi `Enter username:` | GRUB có mật khẩu → xem **mục 7** |

## 3. Sửa lệnh boot

1. Ở menu GRUB, để vạch sáng tại **`*Ubuntu`** (không chọn *Advanced options*).
2. Bấm phím **`e`** — **không** bấm Enter, **không** click chuột.
3. Dùng mũi tên tìm dòng bắt đầu bằng **`linux /vmlinuz...`**:
   - Đổi **`ro`** → **`rw`**
   - Bấm **End**, thêm vào cuối dòng: ` init=/bin/bash`

   Ví dụ sau khi sửa:
   ```
   linux /vmlinuz-5.4.0-122-generic root=/dev/mapper/ubuntu--vg-root--lv rw maybe-ubiquity init=/bin/bash
   ```
4. Bấm **Ctrl+X** (hoặc **F10**) để boot.
5. Đợi dấu nhắc **`root@(none):/#`**.

> Ở chế độ này **systemd, mạng, SSH chưa chạy** — `systemctl` báo *"System has not been booted with systemd"* là **bình thường**. Không SSH vào được cho đến khi khởi động lại bình thường (mục 5).

## 4. Sửa trong shell root

### 4.1. Mở quyền ghi
```bash
mount -o remount,rw /
```

### 4.2. Tạo / đặt lại mật khẩu user `hunghv`
```bash
# Tạo nếu chưa có (đủ home + bash + nhóm sudo)
id hunghv || useradd -m -s /bin/bash -G sudo hunghv

# Nếu user đã có nhưng thiếu home / sai shell
usermod -s /bin/bash -aG sudo hunghv
mkdir -p /home/hunghv && cp -rn /etc/skel/. /home/hunghv && chown -R hunghv:hunghv /home/hunghv

# Đặt mật khẩu (dùng usermod vì "passwd" hay lỗi trên máy hardening CIS)
usermod -p "$(openssl passwd -6 'MatKhauTam123')" hunghv
usermod -U hunghv
passwd -S hunghv          # cột 2 phải là P
```
> Mật khẩu tạm nên chỉ gồm chữ + số (console vSphere hay gõ sai ký tự đặc biệt). Nếu ký tự bị sai: bấm **Enforce US Keyboard Layout**, tắt Unikey.

Nếu `usermod` báo *cannot lock* / *Authentication token*:
```bash
chattr -i /etc/shadow /etc/passwd /etc/gshadow /etc/group
```

### 4.3. Mở khóa tài khoản (đăng nhập sai nhiều lần)
```bash
pam_tally2 -u hunghv          # xem số lần sai (Ubuntu 20.04)
pam_tally2 -u hunghv -r       # reset
faillock --user hunghv --reset 2>/dev/null   # Ubuntu 22.04
```

### 4.4. Cho phép hunghv SSH (AllowUsers)
```bash
grep -RnE '^\s*(AllowUsers|PermitRootLogin|PasswordAuthentication)' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
```
- Có dòng `AllowUsers` mà thiếu hunghv → sửa file đó (`nano <file>`), thêm vào cuối dòng:
  - `hunghv@192.168.200.12 hunghv@192.168.200.195` (chỉ từ máy quản trị), hoặc
  - `hunghv` (từ mọi IP).
- `PasswordAuthentication no` → đổi thành `yes` nếu cần đăng nhập bằng mật khẩu.

### 4.5. Gỡ chặn IP quản trị (fail2ban) và đảm bảo SSH khởi động
```bash
# fail2ban: bỏ qua IP quản trị + xóa danh sách IP đã bị cấm
[ -d /etc/fail2ban ] && printf '\n[DEFAULT]\nignoreip = 127.0.0.1/8 192.168.200.12 192.168.200.195\n' >> /etc/fail2ban/jail.local
mv /var/lib/fail2ban/fail2ban.sqlite3 /var/lib/fail2ban/fail2ban.sqlite3.bak 2>/dev/null

# Host key + kiểm tra cấu hình sshd + bật SSH khi khởi động
ssh-keygen -A
/usr/sbin/sshd -t && echo "SSH CONFIG OK"
ln -sf /lib/systemd/system/ssh.service /etc/systemd/system/multi-user.target.wants/ssh.service
```
> Nếu `sshd -t` **báo lỗi** → sửa dòng lỗi trước khi reboot, nếu không SSH sẽ không chạy.

## 5. Khởi động lại bình thường
```bash
sync
exec /sbin/init
```
Nếu treo → bấm **Send Ctrl+Alt+Del**. Chờ tới dấu nhắc **`<hostname> login:`**.

## 6. Kiểm tra sau khi boot

1. **Đăng nhập trên console** bằng `hunghv` trước (xác nhận mật khẩu) — chỉ thử 1 lần cẩn thận.
2. Từ **setup2f (192.168.200.12)**:
   ```bash
   ssh hunghv@<IP_VM>
   ```
   - Báo *REMOTE HOST IDENTIFICATION HAS CHANGED* → `ssh-keygen -f /root/.ssh/known_hosts -R <IP_VM>` rồi SSH lại.
3. Nếu vẫn không vào được, xem log trên console:
   ```bash
   sudo tail -20 /var/log/auth.log
   ```

| Log / lỗi | Nguyên nhân | Xử lý |
|---|---|---|
| `not allowed because not listed in AllowUsers` | Thiếu user@IP trong AllowUsers | Sửa AllowUsers → `sshd -t && systemctl reload ssh` |
| `Failed password` | Sai mật khẩu | Đặt lại mật khẩu |
| Console báo `Login incorrect` dù đúng mật khẩu | Tài khoản bị khóa (pam_tally2/faillock) | Mục 4.3 |
| `Connection refused` | SSH chưa chạy hoặc bị fail2ban/iptables chặn | `systemctl status ssh`, `fail2ban-client status sshd` |
| `Connection timed out` | Firewall chặn / máy chưa có mạng | `iptables -S \| grep 'dport 22'` |

4. Đăng nhập được rồi → **đổi sang mật khẩu thật**:
   ```bash
   sudo usermod -p "$(openssl passwd -6 'MatKhauThat')" hunghv
   ```

## 7. Khi GRUB bị đặt mật khẩu (boot từ ISO)

1. **Power Off** VM.
2. **Edit Settings → CD/DVD drive**: *Datastore ISO File* → chọn ISO Ubuntu (cùng phiên bản), tick **Connect At Power On**.
3. **VM Options → Boot Options**: tick **Force BIOS/EFI setup**, chỉnh boot từ CD trước.
4. Power On → boot ISO → **Try Ubuntu / Rescue** → mở Terminal:
   ```bash
   sudo -i
   lsblk                      # tìm phân vùng root (vd /dev/sda2 hoặc /dev/mapper/ubuntu--vg-ubuntu--lv)
   mount /dev/mapper/ubuntu--vg-ubuntu--lv /mnt
   chroot /mnt
   ```
5. Làm **mục 4** (bỏ qua `mount -o remount`), rồi `exit`, tháo ISO, reboot.

## 8. Dọn dẹp

- vSphere: **bỏ tick** *Force BIOS/EFI setup*, đặt lại **Boot Delay = 0**.
- Xóa mật khẩu khỏi lịch sử lệnh nếu đã gõ trong phiên bình thường: `history -d <số_dòng>`.

---

## Lưu ý: lỗi pam_tally2 khiến sudo / Ansible bị khóa tài khoản (Ubuntu 20.04)

Triệu chứng: mỗi lần `sudo` **thành công** vẫn bị cộng 1 lần sai; Ansible chạy vài task `become` là tài khoản bị khóa và không SSH được nữa.

Nguyên nhân: `common-auth` dùng `pam_tally2` nhưng `common-account` lại ghi `pam_tally.so` (module cũ) → bộ đếm không bao giờ được reset.

Sửa:
```bash
cp /etc/pam.d/common-account /etc/pam.d/common-account.bak
sed -i 's/^account\s\+required\s\+pam_tally\.so/account required pam_tally2.so/' /etc/pam.d/common-account
grep -q pam_tally2 /etc/pam.d/common-account || echo 'account required pam_tally2.so' >> /etc/pam.d/common-account
pam_tally2 -u hunghv -r
```
Kiểm tra: `sudo -k; sudo -i` vài lần → `pam_tally2 -u hunghv` vẫn **0**.