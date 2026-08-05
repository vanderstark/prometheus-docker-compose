# Prometheus Docker Compose

Deploy Prometheus (time-series database & metrics collector) + Node
Exporter + cAdvisor menggunakan Docker Compose, berbasis image resmi
Prometheus (1,9 miliar+ pull), untuk dijalankan di Ubuntu 24.04 LTS
(atau OS Linux lain yang support Docker).

> Ini adalah versi Docker dari tutorial instalasi manual di
> [prometheus-ubuntu24-tutorial](https://github.com/vanderstark/prometheus-ubuntu24-tutorial).
> Pasangan alami dengan
> [grafana-docker-compose](https://github.com/vanderstark/grafana-docker-compose)
> untuk visualisasi.

## Struktur Repo

```
prometheus-docker-compose/
├── docker-compose.yml
└── config/
    ├── prometheus.yml                          # konfigurasi scrape target
    └── targets/
        └── example-rack1.json.disabled          # contoh file service discovery untuk server eksternal
```

## Komponen

| Service | Image | Fungsi |
|---|---|---|
| `prometheus` | `prom/prometheus:latest` | Time-series database + query engine |
| `node-exporter` | `prom/node-exporter:latest` | Metrik host Docker (CPU, RAM, disk, network) |
| `cadvisor` | `gcr.io/cadvisor/cadvisor:latest` | Metrik resource per-container Docker |

## Prasyarat

- Docker Engine + Docker Compose plugin v2
  ```bash
  curl -fsSL https://get.docker.com | sudo sh
  sudo usermod -aG docker $USER   # logout/login setelah ini
  ```
- Minimal spek: 2 vCPU, 2GB RAM, 20GB disk (retensi data 30 hari default)

## Cara Pakai

```bash
git clone <url-repo-ini>
cd prometheus-docker-compose

# Jalankan langsung — tidak perlu .env, config sudah include default
docker compose up -d

# Cek status
docker compose ps
docker compose logs -f prometheus

# Akses Web UI
#    http://localhost:9090
```

Cek `Status > Targets` di Web UI — pastikan `prometheus`,
`node-exporter`, dan `cadvisor` semua berstatus **UP**.

## Menambahkan Server Eksternal (Di Luar Docker Host Ini)

Untuk monitoring server lain (bukan container), install Node Exporter
**native** di server tersebut (lihat script
`install-node-exporter-agent.sh` dari repo
[prometheus-ubuntu24-tutorial](https://github.com/vanderstark/prometheus-ubuntu24-tutorial)),
lalu daftarkan via file-based service discovery:

```bash
# Aktifkan contoh yang sudah disediakan
mv config/targets/example-rack1.json.disabled config/targets/rack1.json

# Edit isi file, sesuaikan IP server yang sebenarnya
nano config/targets/rack1.json
```

Prometheus otomatis mendeteksi file baru di folder `targets/` tanpa
perlu restart (fitur `file_sd_configs`) — cukup tunggu beberapa detik.

## Menghubungkan ke Grafana

1. Di Grafana: `Connections > Data sources > Add data source > Prometheus`
2. URL: `http://<IP-HOST-DOCKER>:9090` (jika Grafana di server berbeda)
   atau `http://prometheus:9090` (jika Grafana dijalankan di Docker
   network yang sama — perlu di-attach ke network `prometheus-net`)
3. Save & Test
4. Import dashboard komunitas:
   - **Node Exporter**: ID `1860`
   - **cAdvisor (Docker containers)**: ID `19908` atau `14282`

## Reload Konfigurasi Tanpa Restart

Karena `--web.enable-lifecycle` sudah diaktifkan, config bisa di-reload
tanpa restart container:

```bash
curl -X POST http://localhost:9090/-/reload
```

## Menghubungkan Alertmanager (Opsional)

Untuk notifikasi alert (Telegram, email, dll), tambahkan service
`alertmanager` (image resmi `prom/alertmanager`) ke `docker-compose.yml`
dan referensikan di `config/prometheus.yml` bagian `alerting >
alertmanagers`. Di luar cakupan setup dasar ini — bisa diminta terpisah
kalau Bos butuh.

Alternatif lebih simpel: gunakan Grafana Alerting yang sudah terhubung
ke Prometheus sebagai data source (lihat
[grafana-docker-compose](https://github.com/vanderstark/grafana-docker-compose)).

## Verifikasi Instalasi

```bash
docker compose ps
# semua 3 service harus "Up"

curl http://localhost:9090/-/healthy
# harus return "Prometheus Server is Healthy."
```

## Keamanan

- **Prometheus TIDAK punya autentikasi bawaan** — port `9090` di-bind ke
  `127.0.0.1` secara default. Untuk akses dari luar host Docker,
  gunakan reverse proxy + basic auth/OAuth (Traefik/Nginx Proxy Manager)
- Port `9100` (Node Exporter) dan `8085` (cAdvisor) juga di-bind ke
  `127.0.0.1` — data internal, tidak perlu diakses langsung dari luar
  (Prometheus yang scrape via Docker network internal)
- Volume `prometheus_data` menyimpan seluruh histori metrik — backup
  berkala jika data historis penting

## Update Prometheus

```bash
docker compose pull
docker compose up -d
```

## Referensi Resmi

- Image Docker resmi: https://hub.docker.com/r/prom/prometheus
- Dokumentasi Docker deployment: https://prometheus.io/docs/prometheus/latest/installation/#using-docker
- cAdvisor: https://github.com/google/cadvisor
- Dokumentasi Prometheus: https://prometheus.io/docs/introduction/overview/

## Lisensi

MIT (untuk konfigurasi Docker Compose ini) — Prometheus sendiri
berlisensi Apache 2.0. Silakan digunakan dan dimodifikasi bebas.
