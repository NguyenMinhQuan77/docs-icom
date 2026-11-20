# HƯỚNG DẪN TRIỂN KHAI WEB ICPASS.VN

Tài liệu hướng dẫn triển khai ứng dụng web **icpass.vn** lên máy chủ **App (Ubuntu 20.04)** và cấu hình **Reverse Proxy (Nginx + SSL Let's Encrypt)** để công khai ra ngoài Internet.

---

## 🏗️ 1. MÔ HÌNH KIẾN TRÚC

```text
[ Người dùng Internet ]
          │ (Truy cập https://icpass.vn)
          ▼
[ Máy chủ PROXY (sys-proxy1f) ]
    - Nhận traffic: Port 80 (HTTP) & Port 443 (HTTPS)
    - Quản lý chứng chỉ SSL Let's Encrypt
    - Chuyển tiếp nội bộ (Reverse Proxy) tới: http://<IP_APP>:8085
          │
          ▼ (Mạng LAN nội bộ)
[ Máy chủ APP (Ubuntu 20.04) ]
    - Web server: Nginx lắng nghe cổng 8085
    - Thư mục mã nguồn: /var/www/icpass.vn (Static HTML/CSS/JS)
```

---

## 🚀 2. CẤU HÌNH TRÊN MÁY CHỦ APP (Ubuntu 20.04)

### Bước 2.1: Cài đặt Nginx & Git (nếu chưa có)
```bash
sudo apt update
sudo apt install -y nginx git
```

### Bước 2.2: Clone mã nguồn về thư mục web
```bash
# Tạo thư mục chứa web
sudo mkdir -p /var/www/icpass.vn

# Clone code từ GitLab
sudo git clone https://git.i-com.vn/vas/icpass/icpass.vn.git /var/www/icpass.vn

# Phân quyền chuẩn cho user www-data của Nginx
sudo chown -R www-data:www-data /var/www/icpass.vn
sudo chmod -R 755 /var/www/icpass.vn
```

### Bước 2.3: Tạo file cấu hình Nginx trên App
Tạo file vhost mới:
```bash
sudo nano /etc/nginx/sites-available/icpass.vn.conf
```

Dán nội dung sau vào *(lắng nghe cổng nội bộ `8085`)*:
```nginx
server {
    listen 8085;
    server_name _;

    root /var/www/icpass.vn;
    index index.html index.htm;

    access_log /var/log/nginx/icpass.vn_access.log;
    error_log  /var/log/nginx/icpass.vn_error.log error;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # Bật cache tĩnh cho CSS, JS, Ảnh
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2|ttf|eot)$ {
        expires 30d;
        add_header Cache-Control "public, no-transform";
    }

    # Chặn truy cập file ẩn và thư mục .git
    location ~ /\. {
        deny all;
        access_log off;
        log_not_found off;
    }
}
```

### Bước 2.4: Kích hoạt site và kiểm tra Nginx
```bash
# Kích hoạt site
sudo ln -sf /etc/nginx/sites-available/icpass.vn.conf /etc/nginx/sites-enabled/

# Kiểm tra cú pháp cấu hình
sudo nginx -t

# Reload Nginx
sudo systemctl reload nginx
```

### Bước 2.5: Kiểm tra cục bộ trên App
```bash
curl -I http://127.0.0.1:8085
```
> Nếu trả về `HTTP/1.1 200 OK` là hoàn thành cấu hình App server.

---

## 🔒 3. CẤU HÌNH TRÊN MÁY CHỦ PROXY (sys-proxy1f)

> **Điều kiện tiên quyết:** Tên miền `icpass.vn` và `www.icpass.vn` phải được trỏ bản ghi **A record** về **IP Public** của máy chủ Proxy.

### Bước 3.1: Tạo cấu hình Port 80 tạm thời để cấp chứng chỉ SSL
Tạo file cấu hình trên Proxy:
```bash
sudo vi /etc/nginx/conf.d/icpass.vn.conf
```

Dán cấu hình tạm:
```nginx
server {
    listen 80;
    server_name icpass.vn www.icpass.vn;

    location /.well-known/acme-challenge/ {
        root /var/www/html;
        allow all;
    }

    location / {
        return 200 "Waiting for SSL...";
    }
}
```

Reload Nginx:
```bash
sudo nginx -t && sudo systemctl reload nginx
```

### Bước 3.2: Xin cấp chứng chỉ SSL miễn phí bằng Certbot
Chạy lệnh:
```bash
sudo certbot certonly --webroot -w /var/www/html -d icpass.vn -d www.icpass.vn
```
> Khi màn hình hiện thông báo `Successfully received certificate` là đã cấp SSL thành công.

### Bước 3.3: Cập nhật cấu hình hoàn chỉnh HTTPS & Proxy vào App
Mở lại file cấu hình:
```bash
sudo vi /etc/nginx/conf.d/icpass.vn.conf
```

Thay toàn bộ bằng cấu hình đầy đủ sau *(thay `192.168.200.xxx` bằng IP nội bộ thật của con App)*:
```nginx
# =============================================================================
# Cấu hình Reverse Proxy cho icpass.vn
# Backend: http://192.168.200.xxx:8085
# =============================================================================

# Block 1: Ép chuyển hướng HTTP -> HTTPS & hỗ trợ Auto-renew SSL
server {
    listen 80;
    server_name icpass.vn www.icpass.vn;

    location /.well-known/acme-challenge/ {
        root /var/www/html;
        allow all;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

# Block 2: Xử lý HTTPS và Proxy vào máy chủ App
server {
    listen 443 ssl http2;
    server_name icpass.vn www.icpass.vn;

    access_log /var/log/nginx/icpass.vn_access.log main;
    error_log  /var/log/nginx/icpass.vn_error.log error;

    # Đường dẫn SSL Let's Encrypt
    ssl_certificate     /etc/letsencrypt/live/icpass.vn/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/icpass.vn/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;

    location / {
        # THAY THẾ IP NỘI BỘ VÀ PORT CỦA MÁY CHỦ APP:
        proxy_pass http://192.168.200.xxx:8085;

        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 60s;
        proxy_send_timeout    60s;
        proxy_read_timeout    60s;
    }

    location ~ /\. {
        deny all;
        access_log off;
        log_not_found off;
    }
}
```

### Bước 3.4: Kiểm tra và Reload Nginx trên Proxy
```bash
sudo nginx -t
sudo systemctl reload nginx
```

---

## 🔄 4. QUY TRÌNH CẬP NHẬT CODE MỚI (UPDATE WEB)

Khi có bản cập nhật code mới trên GitLab, chỉ cần chạy các lệnh sau trên **con App**:
```bash
cd /var/www/icpass.vn
sudo git pull origin master
sudo chown -R www-data:www-data /var/www/icpass.vn
```
> Vì là web tĩnh HTML/CSS/JS, sau khi `git pull` xong là web lập tức nhận code mới, **không cần reload Nginx**.
