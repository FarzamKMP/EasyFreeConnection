<div dir="rtl">

# نصب‌کننده خودکار OpenVPN

اسکریپت Bash برای نصب، پیکربندی و مدیریت سرور OpenVPN روی لینوکس — بدون نیاز به تنظیمات دستی.

## پیش‌نیازها

| مورد | جزئیات |
|------|---------|
| سیستم‌عامل | Ubuntu 22.04+، Debian 11+، AlmaLinux/Rocky/CentOS 9+، Fedora |
| دسترسی | `root` یا `sudo` |
| دستگاه TUN | باید فعال باشد (`/dev/net/tun`) |
| ابزارها | `wget` یا `curl` (در صورت نبود، نصب می‌شود) |

## نصب سریع

```bash
curl -O https://raw.githubusercontent.com/FarzamKMP/EasyFreeConnection/main/simple/OpenVPN-EI/openvpn.sh
chmod +x openvpn.sh
sudo bash openvpn.sh
```

یا با wget:

```bash
wget https://raw.githubusercontent.com/FarzamKMP/EasyFreeConnection/main/simple/OpenVPN-EI/openvpn.sh
chmod +x openvpn.sh
sudo bash openvpn.sh
```

> **نکته:** اسکریپت را حتماً با `bash` اجرا کنید، نه با `sh`.

## مراحل نصب اولیه

اسکریپت در اولین اجرا این موارد را می‌پرسد:

1. **آدرس IP** — اگر چندین IP وجود داشته باشد، از شما می‌خواهد انتخاب کنید. اگر سرور پشت NAT باشد، IP عمومی را شناسایی می‌کند.
2. **پروتکل** — UDP (پیش‌فرض، سریع‌تر) یا TCP (برای شبکه‌های محدود)
3. **پورت** — پیش‌فرض `1194`؛ هر عدد تا 65535 قابل قبول است
4. **سرور DNS** — یکی از گزینه‌های زیر:

   | شماره | سرویس |
   |--------|--------|
   | 1 | سیستم (پیش‌فرض) |
   | 2 | Google (8.8.8.8) |
   | 3 | Cloudflare (1.1.1.1) |
   | 4 | OpenDNS |
   | 5 | Quad9 |
   | 6 | Gcore |
   | 7 | AdGuard |
   | 8 | DNS سفارشی |

5. **نام کلاینت** — پیش‌فرض `client`

پس از اتمام، فایل `.ovpn` کنار اسکریپت ذخیره می‌شود.

## مدیریت پس از نصب

با اجرای مجدد اسکریپت، منوی مدیریت نمایش داده می‌شود:

```bash
sudo bash openvpn.sh
```

```
OpenVPN is already installed.

Select an option:
   1) Add a new client
   2) Revoke an existing client
   3) Remove OpenVPN
   4) Exit
```

### افزودن کلاینت جدید

گزینه `1` را انتخاب کنید، یک نام وارد کنید. فایل `نام-کلاینت.ovpn` در همان پوشه اسکریپت ایجاد می‌شود.

### لغو دسترسی کلاینت

گزینه `2` را انتخاب کنید، کلاینت مورد نظر را از لیست انتخاب و تأیید کنید.

### حذف کامل OpenVPN

گزینه `3` را انتخاب کنید. تمام سرویس‌ها، گواهی‌نامه‌ها و قوانین فایروال پاک می‌شوند.

## استفاده از فایل کانفیگ کلاینت

فایل `.ovpn` تولید شده را به دستگاه کلاینت منتقل کنید:

```bash
scp root@IP-سرور:~/client.ovpn .
```

سپس با یکی از کلاینت‌های زیر وصل شوید:

| پلتفرم | کلاینت پیشنهادی |
|--------|----------------|
| Windows | [OpenVPN GUI](https://openvpn.net/community-downloads/) |
| macOS | [Tunnelblick](https://tunnelblick.net/) |
| Linux | `sudo apt install openvpn && sudo openvpn client.ovpn` |
| Android | OpenVPN for Android (Play Store) |
| iOS | OpenVPN Connect (App Store) |

## امنیت

- رمزگذاری با **TLS-Crypt** (احراز هویت و رمزنگاری همزمان)
- احراز هویت با **SHA-512**
- گواهی‌نامه‌ها با اعتبار **10 ساله** از طریق EasyRSA 3.2.6
- پارامترهای DH از گروه امن **ffdhe2048**
- فایروال به صورت خودکار تنظیم می‌شود (firewalld یا iptables)

## عیب‌یابی

**خطا: `TUN device not available`**
در پنل کنترل VPS خود، TUN/TAP را فعال کنید.

**خطا: `needs to be run with bash`**
از `bash openvpn.sh` استفاده کنید، نه `sh openvpn.sh`.

**خطا: `superuser privileges`**
اسکریپت را با `sudo` اجرا کنید.

**کانکشن وصل نمی‌شود**
مطمئن شوید پورت انتخابی در فایروال VPS/ابری شما نیز باز باشد.

</div>

---

# OpenVPN Auto-Installer

A Bash script to install, configure, and manage an OpenVPN server on Linux — no manual configuration needed.

## Requirements

| Item | Details |
|------|---------|
| OS | Ubuntu 22.04+, Debian 11+, AlmaLinux/Rocky/CentOS 9+, Fedora |
| Access | `root` or `sudo` |
| TUN device | Must be enabled (`/dev/net/tun`) |
| Tools | `wget` or `curl` (installed automatically if missing) |

## Quick Install

```bash
curl -O https://raw.githubusercontent.com/FarzamKMP/EasyFreeConnection/main/simple/OpenVPN-EI/openvpn.sh
chmod +x openvpn.sh
sudo bash openvpn.sh
```

Or with wget:

```bash
wget https://raw.githubusercontent.com/FarzamKMP/EasyFreeConnection/main/simple/OpenVPN-EI/openvpn.sh
chmod +x openvpn.sh
sudo bash openvpn.sh
```

> **Important:** Run the script with `bash`, not `sh`.

## First Run — Setup Wizard

On first run the script asks:

1. **IP address** — auto-detected; if multiple IPs exist you choose one. Public IP is auto-fetched for NAT servers.
2. **Protocol** — UDP (default, faster) or TCP (for restricted networks)
3. **Port** — default `1194`; any value up to 65535
4. **DNS server** — choose from:

   | # | Service |
   |---|---------|
   | 1 | System resolvers (default) |
   | 2 | Google (8.8.8.8) |
   | 3 | Cloudflare (1.1.1.1) |
   | 4 | OpenDNS |
   | 5 | Quad9 |
   | 6 | Gcore |
   | 7 | AdGuard |
   | 8 | Custom DNS |

5. **Client name** — default `client`

When finished, a `.ovpn` config file is saved in the same directory as the script.

## Post-Install Management

Re-run the script at any time to manage the server:

```bash
sudo bash openvpn.sh
```

```
OpenVPN is already installed.

Select an option:
   1) Add a new client
   2) Revoke an existing client
   3) Remove OpenVPN
   4) Exit
```

### Add a New Client

Select option `1`, enter a name. A `name.ovpn` file is created in the script's directory.

### Revoke a Client

Select option `2`, pick the client from the list, and confirm. The certificate is revoked immediately.

### Remove OpenVPN

Select option `3` and confirm. All services, certificates, and firewall rules are cleaned up.

## Using the Client Config

Copy the `.ovpn` file to the client device:

```bash
scp root@SERVER_IP:~/client.ovpn .
```

Then connect using any OpenVPN client:

| Platform | Recommended Client |
|----------|--------------------|
| Windows | [OpenVPN GUI](https://openvpn.net/community-downloads/) |
| macOS | [Tunnelblick](https://tunnelblick.net/) |
| Linux | `sudo apt install openvpn && sudo openvpn client.ovpn` |
| Android | OpenVPN for Android (Play Store) |
| iOS | OpenVPN Connect (App Store) |

## Security

- **TLS-Crypt** — simultaneous authentication and encryption of control channel
- **SHA-512** HMAC authentication
- Certificates valid for **10 years** via EasyRSA 3.2.6
- DH parameters from the safe **ffdhe2048** group
- Firewall configured automatically (firewalld or iptables)
- SELinux-compatible when custom ports are used

## Troubleshooting

**Error: `TUN device not available`**  
Enable TUN/TAP in your VPS control panel.

**Error: `needs to be run with bash`**  
Use `bash openvpn.sh`, not `sh openvpn.sh`.

**Error: `superuser privileges`**  
Run with `sudo bash openvpn.sh`.

**Cannot connect after setup**  
Make sure the chosen port is also open in your cloud provider's external firewall/security group.

## Credits

Based on [openvpn-install](https://github.com/Nyr/openvpn-install) by Nyr, released under the MIT License.
