# IPC - Iptables Port Controller

IPC (Iptables Port Controller) adalah script manajemen firewall yang sederhana dan powerful untuk mengelola aturan iptables dengan mudah. Dirancang untuk pengguna yang ingin mengatur port firewall tanpa harus menghafal perintah iptables yang kompleks.

## Fitur Utama

| Fitur | Deskripsi |
|-------|-----------|
| Manajemen Port Mudah | Buka/tutup port dengan satu perintah |
| Dukungan TCP/UDP | Bisa memilih protocol TCP, UDP, atau keduanya |
| IPv4 & IPv6 Support | Mendukung kedua versi IP |
| Persistent Rules | Aturan tetap ada setelah reboot |
| Default Policies | INPUT DROP, OUTPUT ACCEPT, FORWARD DROP |

## Persyaratan Sistem

### Recommended
- Debian/Ubuntu: `iptables-persistent` atau `netfilter-persistent`
- RHEL/CentOS: `iptables-services`

## Instalasi

### Clone Repository

```bash
git clone https://git.ricalnet.my.id/rical/digital-independence.git
cd digital-independence
chmod +x ipc
sudo cp ipc /usr/local/bin/
```

### Install Dependencies

Debian/Ubuntu:
```bash
sudo apt update
sudo apt install iptables iptables-persistent
```
RHEL/CentOS/Fedora:
```bash
sudo yum install iptables iptables-services
# atau
sudo dnf install iptables iptables-services
```

## Konfigurasi Awal

### Step 1: Setup Persistence

```bash
sudo ipc setup-persistence
```

Script akan mendeteksi OS dan menginstall package persistence yang sesuai.

### Step 2: Inisialisasi Firewall

```bash
sudo ipc init
```

Akan mengatur default policies:
- **INPUT**: DROP (deny incoming)
- **OUTPUT**: ACCEPT (allow outgoing)
- **FORWARD**: DROP (routing disabled)

### Step 3: Buka Port SSH

```bash
sudo ipc enable 22
```

> [!WARNING]
> Jika Anda mengakses server via SSH, **selalu buka port SSH terlebih dahulu!**. Jangan sampai terkunci dari server.

## Penggunaan

### Sintaks Dasar

```bash
sudo ipc [COMMAND] [OPTIONS]
```

### Command Overview

| Command | Deskripsi |
|---------|-----------|
| `init` | Inisialisasi firewall pertama kali |
| `enable PORT [IPVERSION] [PROTOCOL]` | Membuka port |
| `disable PORT [IPVERSION] [PROTOCOL]` | Menutup port |
| `status` | Menampilkan status firewall |
| `reset` | Reset semua aturan |
| `list` | Menampilkan semua aturan |
| `persist` | Menyimpan aturan secara manual |
| `setup-persistence` | Install persistence |
| `check-persist` | Cek metode persistence |
| `help` | Menampilkan bantuan |
| `version` | Menampilkan versi |

### Parameter

| Parameter | Nilai | Default | Deskripsi |
|-----------|-------|---------|-----------|
| `PORT` | 1-65535 | - | Nomor port |
| `IPVERSION` | 4, 6, both | 4 | Versi IP |
| `PROTOCOL` | tcp, udp, both | tcp | Protocol |

## Contoh Penggunaan

### Basic Usage

```bash
# Inisialisasi firewall
sudo ipc init

# Buka port 22 (SSH) - WAJIB!
sudo ipc enable 22

# Buka port 80 (HTTP)
sudo ipc enable 80

# Buka port 443 (HTTPS)
sudo ipc enable 443

# Cek status
sudo ipc status
```

### Advanced Usage

```bash
# Buka port 53 UDP (DNS)
sudo ipc enable 53 4 udp

# Buka port 443 TCP untuk IPv6 saja
sudo ipc enable 443 6 tcp

# Buka port 22 untuk TCP & UDP, IPv4 & IPv6
sudo ipc enable 22 both both

# Buka port 8080 tanpa menghapus aturan lain
sudo ipc enable 8080

# Tutup port 80
sudo ipc disable 80

# Tutup port 53 UDP untuk IPv4 & IPv6
sudo ipc disable 53 both udp

# Lihat semua aturan
sudo ipc list

# Reset semua aturan (ada konfirmasi)
sudo ipc reset

# Simpan aturan secara manual
sudo ipc persist
```

### Use Cases

#### 1. Web Server (Nginx/Apache)

```bash
sudo ipc enable 22    # SSH
sudo ipc enable 80    # HTTP
sudo ipc enable 443   # HTTPS
sudo ipc status
```

#### 2. Database Server (MySQL/PostgreSQL)

```bash
sudo ipc enable 22    # SSH
sudo ipc enable 3306  # MySQL
sudo ipc enable 5432  # PostgreSQL
```

#### 3. Mail Server

```bash
sudo ipc enable 22    # SSH
sudo ipc enable 25    # SMTP
sudo ipc enable 587   # SMTP Submission
sudo ipc enable 993   # IMAPS
sudo ipc enable 995   # POP3S
```

#### 4. VPN Server

```bash
sudo ipc enable 22     # SSH
sudo ipc enable 1194   # OpenVPN
sudo ipc enable 51820  # WireGuard
sudo ipc enable 1701   # L2TP
```

## Persistence (Penyimpanan Aturan)

### Apa itu Persistence?

Persistence adalah mekanisme untuk menyimpan aturan firewall agar tetap ada setelah server direboot.

### Metode yang Didukung

| Metode | OS | Deskripsi |
|--------|-----|-----------|
| `netfilter-persistent` | Debian/Ubuntu (modern) | Service systemd |
| `iptables-persistent` | Debian/Ubuntu | Package legacy |
| `service-save` | RHEL/CentOS | Service iptables save |
| `if-pre-up` | Debian/Ubuntu | Script di if-pre-up.d |
| `manual-save` | Semua | Manual save ke file |

### Cek Metode Persistence

```bash
sudo ipc check-persist
```

Output:
```
========================================
    CEK METODE PERSISTENCE             
========================================

Metode yang terdeteksi: netfilter-persistent
  Package: netfilter-persistent / iptables-persistent
  Service: active
  Rules file: /etc/iptables/rules.v4 (IPv4)
  Rules file: /etc/iptables/rules.v6 (IPv6)
  IPv4 Rules exist: Yes
  IPv6 Rules exist: Yes
```

### Setup Persistence

```bash
# Install persistence otomatis
sudo ipc setup-persistence

# Service akan di-enable dan di-start
```

## Struktur File

```
/etc/iptables/
├── rules.v4          # Aturan IPv4 (PENTING!)
└── rules.v6          # Aturan IPv6 (PENTING!)

/usr/lib/systemd/system/
└── netfilter-persistent.service  # Service persistence

/usr/share/netfilter-persistent/plugins.d/
├── 15-ip4tables      # Plugin IPv4
└── 25-ip6tables      # Plugin IPv6

/usr/local/bin/
└── ipc               # Script utama
```

### Backup yang Disarankan

```bash
# Backup rules
sudo mkdir -p /root/firewall_backup
sudo cp /etc/iptables/rules.v4 /root/firewall_backup/rules.v4.$(date +%Y%m%d_%H%M%S)
sudo cp /etc/iptables/rules.v6 /root/firewall_backup/rules.v6.$(date +%Y%m%d_%H%M%S)

# Lihat backup
ls -la /root/firewall_backup/
```

## Keamanan

### Default Policies

| Policy | Value | Deskripsi |
|--------|-------|-----------|
| INPUT | DROP | Semua incoming ditolak |
| OUTPUT | ACCEPT | Semua outgoing diizinkan |
| FORWARD | DROP | Routing disabled |

### Aturan Dasar

1. **Loopback**: Semua traffic ke `lo` diizinkan
2. **Established/Related**: Koneksi yang sudah terbentuk diizinkan
3. **Custom Ports**: Hanya port yang Anda buka yang diizinkan

### Best Practices

1. Selalu buka port SSH pertama:
    ```bash
    sudo ipc enable 22
    ```

2. Verifikasi aturan
    ```bash
    sudo ipc status
    ```

3. Backup sebelum reset
    ```bash
    sudo cp /etc/iptables/rules.v4 ~/backup_rules.v4
    ```

4. Gunakan konfirmasi untuk reset
    ```bash
    sudo ipc reset  # Ada prompt konfirmasi
    ```

5. Cek log jika ada masalah
    ```bash
    sudo journalctl -u netfilter-persistent
    ```

## Command Reference

### Full Command List

```bash
# Inisialisasi
ipc init                    # Setup awal firewall

# Manajemen Port
ipc enable PORT [IP] [PROTO]   # Buka port
ipc disable PORT [IP] [PROTO]  # Tutup port

# Monitoring
ipc status                  # Status firewall
ipc list                    # Semua aturan

# Maintenance
ipc persist                 # Simpan aturan
ipc reset                   # Reset semua (dengan konfirmasi)
ipc setup-persistence       # Install persistence
ipc check-persist           # Cek persistence

# Informasi
ipc help                    # Bantuan
ipc version                 # Versi
```

### Parameter Details

#### PORT
- Range: 1-65535
- Wajib diisi
- Contoh: `22`, `80`, `443`

#### IPVERSION
- Nilai: `4`, `6`, `both`
- Default: `4`
- Contoh: `ipc enable 80 4` (IPv4), `ipc enable 443 6` (IPv6)

#### PROTOCOL
- Nilai: `tcp`, `udp`, `both`
- Default: `tcp`
- Contoh: `ipc enable 53 4 udp` (UDP), `ipc enable 22 both both` (TCP+UDP)

## Lisensi

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.

## Credits

- **Inspiration**: iptables, ufw, firewalld