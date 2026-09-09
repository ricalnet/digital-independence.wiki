## Pegang Prinsip KISS (Keep It Simple, Stupid!)

```bash
git clone https://github.com/ricalnet/digital-independence.git
cd digital-independence

./install-podman-on-debian.sh
```

> Saat instalasi, tambahkan registri berikut ke `/etc/containers/registries.conf`:
> ```
> unqualified-search-registries = ["docker.io", "ghcr.io", "dock.mau.dev"]
> ```

## Persiapan Lingkungan

Gunakan `dipen env` untuk membuat dan mengedit berkas `.env` sesuai layanan yang dibutuhkan:

```bash
dipen env <layanan1> <layanan2> <layanan3>
```

## Menjalankan Layanan

### Mulai Cepat

Setelah konfigurasi selesai, jalankan layanan dengan:

```bash
dipen up <layanan1> <layanan2> <layanan3>
```

Akses layanan di `http://localhost:<port>`.

> Langkah di atas sudah mencakup sebagian besar layanan. Jika layanan tidak tercantum di bagian berikut, konfigurasi bawaan sudah cukup.

## Penyesuaian Khusus Layanan

Beberapa layanan memerlukan pengaturan tambahan:

### element-web
```bash
cp digital-independence/element-web/config/element-web-config-example.json digital-independence/element-web/config/element-web-config.json
```

### immich
(opsional, tergantung `UPLOAD_LOCATION` di `.env`)
```bash
mkdir data
```

### jellyfin
(lokasi media tergantung `MEDIA_PATH` di `.env`, bawaan: `./media`)
```bash
mkdir -p cache config media
```

### navidrome
(lokasi musik tergantung `MEDIA_PATH` di `.env`, bawaan: `./music`)
```bash
mkdir music
```

### open-webui
Jika memakai Ollama, cukup aktifkan bagian terkait di `compose.yaml` dan `.env`.

### pi-hole
Opsional, direkomendasikan untuk dnscrypt-proxy:
```bash
cp digital-independence/pi-hole/dnscrypt-config/dnscrypt-proxy.template.toml digital-independence/pi-hole/dnscrypt-config/dnscrypt-proxy.toml
```

### synapse dan mautrix
Memerlukan konfigurasi lebih lanjut. Panduan lengkap:  
[Panduan Deployment Matrix Synapse Self-Hosted dengan Mautrix Bridge](https://docs.ricalnet.my.id/posts/panduan-deployment-matrix-synapse-self-hosted-dengan-mautrix-bridge-whatsapp-dan-telegram/)

## Menyebarkan Layanan

### 🧅 Tor Hidden Service
Akses anonim melalui jaringan Tor.
- 📖 [Panduan Implementasi Hidden Service Tor](https://docs.ricalnet.my.id/posts/panduan-implementasi-hidden-service-tor/)

### ☁️ Cloudflare Tunnel
Akses tanpa membuka port firewall.
- 📖 [Panduan Lengkap Cloudflare Tunnel](https://docs.ricalnet.my.id/posts/panduan-lengkap-mengonfigurasi-cloudflare-tunnel-untuk-ekspos-layanan-lokal/)