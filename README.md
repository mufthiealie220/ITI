# 🚀 Infrastruktur Server Ubuntu
## Web Server, Database, DNS, Mail Server, Suricata, Loki, Promtail, dan Grafana

Project ini merupakan implementasi server berbasis Ubuntu yang terdiri dari:

- 🌐 Nginx Web Server
- 🐘 PHP-FPM
- 🗄️ MySQL Database Server
- 🌍 Bind9 DNS Server
- 📧 Postfix Mail Server
- 🛡️ Suricata IDS
- 📊 Loki Log Aggregation
- 📥 Promtail Log Collector
- 📈 Grafana Monitoring Dashboard

---

# Struktur Direktori

## Nginx

### Konfigurasi utama

```text
/etc/nginx/nginx.conf
```

Edit:

```bash
sudo nano /etc/nginx/nginx.conf
```

### Virtual Host

```text
/var/etc/nginx/sites-available/
```

atau

```text
/etc/nginx/sites-available/
```

Contoh:

```text
default
web
```

Edit:

```bash
sudo nano /etc/nginx/sites-available/web
```

### Site Enabled

```text
/etc/nginx/sites-enabled/
```

Cek:

```bash
ls /etc/nginx/sites-enabled
```

### Root Website

Default:

```text
/var/www/html
```

Custom:

```text
/var/www/web
```

Masuk:

```bash
cd /var/www/web
```

---

# PHP

## Socket PHP

```text
/run/php/php8.3-fpm.sock
```

## Konfigurasi

```text
/etc/php/8.3/fpm/php.ini
```

Edit:

```bash
sudo nano /etc/php/8.3/fpm/php.ini
```

---

# MySQL

Login:

```bash
sudo mysql
```

atau

```bash
mysql -u root -p
```

Port:

```text
3306
```

---

# DNS Server (Bind9)

## Konfigurasi

```text
/etc/bind/named.conf.local
```

Edit:

```bash
sudo nano /etc/bind/named.conf.local
```

## Zone File

Contoh:

```text
/etc/bind/db.mufthie.lab
```

atau

```text
/etc/bind/db.lab
```

Edit:

```bash
sudo nano /etc/bind/db.mufthie.lab
```

Port:

```text
53
```

---

# DNS Resolver

Lokasi:

```text
/etc/resolv.conf
```

Lihat:

```bash
cat /etc/resolv.conf
```

Status:

```bash
resolvectl status
```

---

# Postfix Mail Server

Konfigurasi:

```text
/etc/postfix/main.cf
```

Edit:

```bash
sudo nano /etc/postfix/main.cf
```

Port:

```text
25
```

Tes:

```bash
mail
```

---

# Suricata IDS

## Konfigurasi

```text
/etc/suricata/suricata.yaml
```

Edit:

```bash
sudo nano /etc/suricata/suricata.yaml
```

## Rules

```text
/var/lib/suricata/rules/local.rules
```

Edit:

```bash
sudo nano /var/lib/suricata/rules/local.rules
```

## Log

```text
/var/log/suricata/
```

Contoh:

```text
fast.log

eve.json

stats.log
```

Realtime:

```bash
tail -f /var/log/suricata/fast.log
```

atau

```bash
tail -f /var/log/suricata/eve.json
```

---

# Loki

## Binary

```text
/usr/local/bin/loki
```

## Konfigurasi

```text
/etc/loki/loki-config.yaml
```

Edit:

```bash
sudo nano /etc/loki/loki-config.yaml
```

## Service

```text
/etc/systemd/system/loki.service
```

Port:

```text
3100
```

Test:

```bash
curl http://localhost:3100
```

atau

```bash
curl http://localhost:3100/ready
```

---

# Promtail

## Binary

```text
/usr/local/bin/promtail
```

## Konfigurasi

```text
/etc/promtail/promtail-config.yaml
```

Edit:

```bash
sudo nano /etc/promtail/promtail-config.yaml
```

## Service

```text
/etc/systemd/system/promtail.service
```

Port:

```text
9080
```

---

# Grafana

## Konfigurasi

```text
/etc/grafana/grafana.ini
```

Edit:

```bash
sudo nano /etc/grafana/grafana.ini
```

## Port

```text
3000
```

Akses melalui browser:

```
http://IP_SERVER:3000
```

Contoh:

```
http://192.168.146.129:3000
```

Login default:

```
Username : admin

Password : admin
```

---

# Port Service

| Service | Port |
|----------|------|
| Nginx | 80 |
| Bind9 DNS | 53 |
| MySQL | 3306 |
| Postfix | 25 |
| Loki | 3100 |
| Promtail | 9080 |
| Grafana | 3000 |
| PHP-FPM | Unix Socket |

---

# Cek Status Service

```bash
sudo systemctl status nginx

sudo systemctl status php8.3-fpm

sudo systemctl status mysql

sudo systemctl status bind9

sudo systemctl status postfix

sudo systemctl status suricata

sudo systemctl status loki

sudo systemctl status promtail

sudo systemctl status grafana-server
```

---

# Monitoring

## Suricata

```bash
tail -f /var/log/suricata/fast.log
```

atau

```bash
tail -f /var/log/suricata/eve.json
```

## Loki

```bash
curl http://localhost:3100/ready
```

## Grafana

```
http://IP_SERVER:3000
```

Tambahkan Data Source:

- Loki

URL:

```
http://localhost:3100
```

Contoh Query:

```logql
{job="suricata"}
```

Contoh menghitung event:

```logql
sum by (event_type) (
  count_over_time({job="suricata"} | json [1m])
)
```

```
echo "===== SSH ====="
sudo ss -tulpn | grep :22

echo "===== WEB SERVER ====="
sudo ss -tulpn | grep :80

echo "===== DNS ====="
sudo ss -tulpn | grep :53

echo "===== MYSQL ====="
sudo ss -tulpn | grep :3306

echo "===== MAIL SERVER ====="
sudo ss -tulpn | grep :25

echo "===== GRAFANA ====="
sudo ss -tulpn | grep :3000

echo "===== LOKI ====="
sudo ss -tulpn | grep :3100

echo "===== PROMTAIL ====="
sudo ss -tulpn | grep :9080
