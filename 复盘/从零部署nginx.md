#装\
sudo apt update\
sudo apt install -y nginx\
nginx -v

---

#建站点
sudo mkdir -p /var/www/mysite\
sudo nano /var/www/mysite/index.html              # ← 漏的\
sudo nano /etc/nginx/conf.d/mysite.conf           # ← 漏的

---

#第二个文件的内容：
nginx\

server {\
    listen 8080;\
    server_name _;\
    root /var/www/mysite;\
    index index.html;\

    location / {\
        try_files $uri $uri/ =404;\
    }\
}

---

#检查 → 生效\
sudo nginx -t\
sudo systemctl reload nginx

---

#验证\
sudo ss -lntp | grep 8080\
curl -I http://127.0.0.1:8080\
curl -s http://127.0.0.1:8080
