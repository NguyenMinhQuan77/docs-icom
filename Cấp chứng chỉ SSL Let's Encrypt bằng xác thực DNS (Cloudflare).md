# Cấp chứng chỉ SSL Let's Encrypt bằng xác thực DNS (Cloudflare)

Áp dụng cho các domain `*.icpass.vn` chạy qua cụm Reverse Proxy ICPASS.

## 1. Bối cảnh

| Thành phần | Giá trị |
|---|---|
| Proxy | `proxy-01` 10.38.223.66, `proxy-02` 10.38.223.67, VIP 10.38.223.68 |
| IP public của các domain | `59.153.245.41` |
| DNS của `icpass.vn` | Cloudflare (`brett.ns.cloudflare.com`, `rose.ns.cloudflare.com`) |
| Domain | `cms`, `wazuh`, `grafana`, `prometheus`, `alertmanager` `.icpass.vn` (chế độ DNS only) |

**Vì sao dùng xác thực DNS thay cho webroot:** cách webroot (HTTP-01) yêu cầu Let's Encrypt gọi được từ Internet vào `http://<domain>/.well-known/...` qua port 80. Hiện port 80 từ Internet chưa vào được proxy (lỗi `Timeout during connect`). Xác thực DNS (DNS-01) chỉ cần tạo một bản ghi TXT trên Cloudflare, **không cần mở port 80**.

---

## 2. Cách 1: Thủ công (tạo bản ghi TXT bằng tay)

Dùng khi cần cert ngay, chưa có API token. **Không tự gia hạn.**

### Bước 1. Chạy certbot trên proxy đang giữ VIP

```bash
ip a | grep 10.38.223.68          # xác nhận proxy đang giữ VIP
certbot certonly --manual --preferred-challenges dns -d wazuh.icpass.vn
```

Certbot dừng lại và hiển thị:

```
Please deploy a DNS TXT record under the name:
_acme-challenge.wazuh.icpass.vn.
with the following value:
<CHUỖI>
Press Enter to Continue
```

Copy `<CHUỖI>`. **Chưa bấm Enter.**

### Bước 2. Tạo bản ghi TXT trên Cloudflare

1. Đăng nhập https://dash.cloudflare.com → chọn domain **icpass.vn**.
2. **DNS → Records → + Add record**.
3. Điền:

| Ô | Giá trị |
|---|---|
| Type | `TXT` |
| Name | `_acme-challenge.wazuh` |
| TTL | Auto |
| Content | `<CHUỖI>` từ certbot |

4. Bấm **Save**.

### Bước 3. Kiểm tra bản ghi đã có hiệu lực

Trên CMD Windows, hoặc trên trang https://toolbox.googleapps.com/apps/dig (chọn TXT):

```cmd
nslookup -type=TXT _acme-challenge.wazuh.icpass.vn 1.1.1.1
```

Khi kết quả hiện đúng `<CHUỖI>`, quay lại cửa sổ certbot và **bấm Enter**.

Kết quả thành công:

```
Successfully received certificate.
Certificate is saved at: /etc/letsencrypt/live/wazuh.icpass.vn/fullchain.pem
Key is saved at:         /etc/letsencrypt/live/wazuh.icpass.vn/privkey.pem
```

> Nếu đã thoát certbot, lần chạy lại sẽ sinh **chuỗi mới**. Phải sửa Content của bản ghi TXT theo chuỗi mới.
> Báo lỗi `Incorrect TXT record`: Content chưa khớp, sửa lại rồi chạy certbot lại.

### Bước 4. Dọn dẹp (không bắt buộc)

Xoá bản ghi TXT `_acme-challenge.wazuh` trên Cloudflare.

---

## 3. Cách 2: Tự động bằng Cloudflare API token (khuyên dùng)

Certbot tự tạo và tự xoá bản ghi TXT, **tự gia hạn**, dùng được cho mọi domain `*.icpass.vn`.

### Bước 1. Tạo API token trên Cloudflare

1. Biểu tượng tài khoản (góc phải trên) → **My Profile → API Tokens → Create Token**.
2. Mẫu **Edit zone DNS** → **Use template**.
3. *Zone Resources*: **Include → Specific zone → icpass.vn**.
4. **Continue to summary → Create Token** → copy token (chỉ hiển thị 1 lần).

### Bước 2. Cài plugin và lưu token trên proxy

```bash
apt install -y python3-certbot-dns-cloudflare
echo 'dns_cloudflare_api_token = <TOKEN>' > /root/.cf.ini
chmod 600 /root/.cf.ini
```

### Bước 3. Xin cert

Một domain:

```bash
certbot certonly --dns-cloudflare --dns-cloudflare-credentials /root/.cf.ini \
  -d wazuh.icpass.vn --deploy-hook "systemctl reload nginx"
```

Nhiều domain cùng lúc (mỗi domain một cert):

```bash
for d in wazuh grafana prometheus alertmanager cms; do
  certbot certonly --dns-cloudflare --dns-cloudflare-credentials /root/.cf.ini \
    -d $d.icpass.vn --deploy-hook "systemctl reload nginx"
done
```

### Bước 4. Kiểm tra gia hạn tự động

```bash
systemctl list-timers | grep certbot
certbot renew --dry-run
```

> Cert xin bằng **cách 1** sẽ không gia hạn được bằng `certbot renew`. Muốn chuyển sang tự động, xin lại bằng **cách 2** cho domain đó.

---

## 4. Bật cert trong nginx

Mỗi domain một file trong `/etc/nginx/conf.d/<domain>.conf`. Trong block `listen 443`:

```nginx
ssl_certificate     /etc/letsencrypt/live/wazuh.icpass.vn/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/wazuh.icpass.vn/privkey.pem;
```

Nếu 2 dòng đang bị comment:

```bash
sed -i 's|^#\s*ssl_certificate|    ssl_certificate|' /etc/nginx/conf.d/wazuh.icpass.vn.conf
grep ssl_certificate /etc/nginx/conf.d/wazuh.icpass.vn.conf
nginx -t && systemctl reload nginx
```

> Mỗi domain phải dùng **cert của chính nó**. Ví dụ `alertmanager` không được dùng cert `cms.icpass.vn`, nếu không trình duyệt báo `NET::ERR_CERT_COMMON_NAME_INVALID`.

Kiểm tra:

```bash
echo | openssl s_client -connect 127.0.0.1:443 -servername wazuh.icpass.vn 2>/dev/null \
  | openssl x509 -noout -subject -dates
```

Kết quả phải là `subject=CN = wazuh.icpass.vn`, và ngày hết hạn khoảng 90 ngày sau.

---

## 5. Đồng bộ cert sang proxy còn lại

Cả 2 proxy phải có cùng cert, để khi VIP chuyển sang proxy kia web không bị lỗi SSL.

**Cách A: dùng cách 2 trên cả 2 proxy (đơn giản nhất)**

Cài plugin và `/root/.cf.ini` trên cả `proxy-01` và `proxy-02`, rồi chạy cùng lệnh certbot trên từng con. Mỗi proxy tự xin và tự gia hạn cert, không cần copy.

**Cách B: copy thủ công qua WinSCP**

Trên proxy nguồn (thay `icom` bằng user WinSCP):

```bash
D=wazuh.icpass.vn
sudo cp -L /etc/letsencrypt/live/$D/fullchain.pem /home/icom/fullchain.pem
sudo cp -L /etc/letsencrypt/live/$D/privkey.pem   /home/icom/privkey.pem
sudo chown icom:icom /home/icom/*.pem
sudo chmod 600 /home/icom/privkey.pem
```

Tải 2 file về bằng WinSCP, rồi **xoá bản tạm**:

```bash
rm -f /home/icom/fullchain.pem /home/icom/privkey.pem
```

Đẩy lên proxy đích vào `/home/icom/`, sau đó:

```bash
D=wazuh.icpass.vn
sudo mkdir -p /etc/nginx/ssl/$D
sudo mv /home/icom/fullchain.pem /home/icom/privkey.pem /etc/nginx/ssl/$D/
sudo chown root:root /etc/nginx/ssl/$D/*
sudo chmod 644 /etc/nginx/ssl/$D/fullchain.pem
sudo chmod 600 /etc/nginx/ssl/$D/privkey.pem

# kiểm tra cert và key khớp nhau (2 md5 phải giống nhau)
sudo openssl x509 -in /etc/nginx/ssl/$D/fullchain.pem -noout -pubkey | md5sum
sudo openssl pkey -in /etc/nginx/ssl/$D/privkey.pem -pubout | md5sum
```

Sửa file nginx trên proxy đích:

```nginx
ssl_certificate     /etc/nginx/ssl/wazuh.icpass.vn/fullchain.pem;
ssl_certificate_key /etc/nginx/ssl/wazuh.icpass.vn/privkey.pem;
```

```bash
sudo nginx -t && sudo systemctl reload nginx
```

> Xoá file `privkey.pem` trên máy Windows sau khi đẩy xong.
> Với cách B, mỗi lần cert gia hạn (khoảng 60 ngày) phải copy lại.

---

## 6. Theo dõi hạn cert

```bash
certbot certificates
```

| Cách xin cert | Gia hạn |
|---|---|
| Cách 1 (thủ công TXT) | Phải làm lại trước ngày hết hạn ~2 tuần |
| Cách 2 (API token) | Tự động qua `certbot.timer` |
| Copy sang proxy kia (cách B) | Copy lại sau mỗi lần gia hạn |

---

## 7. Lỗi thường gặp

| Lỗi | Nguyên nhân | Xử lý |
|---|---|---|
| `Timeout during connect (likely firewall problem)` | Webroot: Internet không vào được port 80 của proxy | Dùng xác thực DNS (tài liệu này) hoặc nhờ mở NAT/firewall port 80 |
| `Invalid response ... 522` | Domain bật Proxied trên Cloudflare, Cloudflare không gọi được về origin | Dùng xác thực DNS, hoặc chuyển bản ghi sang DNS only |
| `Incorrect TXT record` | Content TXT không khớp chuỗi certbot | Sửa Content, chạy certbot lại |
| `NET::ERR_CERT_COMMON_NAME_INVALID` | Domain dùng cert của domain khác | Trỏ `ssl_certificate` về đúng cert của domain |
| `ERR_SSL_PROTOCOL_ERROR` | Block 443 chưa có `ssl_certificate` | Bỏ comment / thêm 2 dòng cert |
| WinSCP `Permission denied` với `privkey.pem` | File thuộc root, quyền 600 | `chown` file tạm cho user WinSCP (mục 5B) |