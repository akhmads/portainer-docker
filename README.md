# portainer-docker

Docker Compose untuk [Portainer CE](https://www.portainer.io/): UI web untuk
mengelola container, image, volume, dan network Docker di satu host.

## Kebutuhan

- Docker Engine
- Docker Compose v2 (`docker compose`, bukan `docker-compose`)

## Instalasi

```bash
git clone https://github.com/akhmads/portainer-docker.git
cd portainer-docker
cp .env.example .env    # opsional; tanpa .env dipakai nilai default
docker compose up -d
```

Buka `http://<ip-host>:9000`, lalu buat akun admin.

> Akun admin harus dibuat **dalam 5 menit** setelah container pertama kali
> jalan. Lewat dari itu Portainer mengunci setup demi keamanan; restart dulu
> containernya: `docker compose restart`.

## Konfigurasi

Semua setelan ada di `.env` (template: `.env.example`, file `.env` tidak
di-commit):

| Variabel               | Default  | Keterangan                                   |
|------------------------|----------|----------------------------------------------|
| `PORTAINER_TAG`        | `latest` | Tag image `portainer/portainer-ce` (mis. `lts`, `2.27.0`) |
| `PORTAINER_PORT`       | `9000`   | Port UI HTTP di host                         |
| `PORTAINER_HTTPS_PORT` | `9443`   | Port UI HTTPS di host                        |

Port HTTPS belum aktif secara default. Untuk mengaktifkannya, buka comment
baris `9443` di `docker-compose.yml`. Portainer memakai sertifikat self-signed
bawaan, jadi browser akan menampilkan peringatan.

Setelah mengubah `.env` atau `docker-compose.yml`:

```bash
docker compose up -d
```

## Perintah sehari-hari

```bash
docker compose ps                         # status
docker compose logs -f                    # log
docker compose pull && docker compose up -d   # update ke image terbaru
docker compose down                       # matikan (data tetap aman)
```

## Data

Data Portainer (user, endpoint, setting) disimpan di named volume
`portainer_data`, bukan di folder repo ini. Volume itu dideklarasikan dengan
`name: portainer_data` supaya compose memakai ulang volume yang sudah ada,
bukan membuat volume baru berprefiks nama project.

Di host yang sudah pernah menjalankan Portainer, saat `up` compose memunculkan
peringatan bahwa volume tersebut tidak dibuat olehnya. Itu wajar dan bisa
diabaikan.

`docker compose down` tidak menghapus volume. Data baru hilang kalau volume
dihapus secara eksplisit (`docker compose down -v` atau
`docker volume rm portainer_data`).

Backup:

```bash
docker compose stop
docker run --rm -v portainer_data:/data -v "$PWD":/backup alpine \
  tar czf /backup/portainer_data.tar.gz -C /data .
docker compose start
```

## Network

Compose ini sengaja tidak bergabung ke network external mana pun. Portainer
mengelola Docker lewat `/var/run/docker.sock`, jadi tidak perlu satu network
dengan container lain, dan file ini langsung jalan di host baru.

Kalau Portainer perlu dijangkau container lain lewat nama (mis. reverse proxy
yang jalan sebagai container), tambahkan network-nya di `docker-compose.yml`:

```yaml
services:
  portainer:
    networks:
      - nama_network

networks:
  nama_network:
    external: true   # network harus sudah ada: docker network create nama_network
```

## Keamanan

Portainer memounting `/var/run/docker.sock`. Artinya siapa pun yang bisa masuk
ke UI-nya punya kendali penuh atas seluruh container, dan secara praktis atas
host itu sendiri. Pakai password admin yang kuat, dan jangan publish port
`9000`/`9443` ke internet. Kalau harus diakses dari luar, taruh di balik VPN
atau reverse proxy dengan HTTPS dan autentikasi.

## Troubleshooting

**`Conflict. The container name "/portainer" is already in use`**
Sudah ada container bernama `portainer` (mis. dari project compose lain).
Hapus dulu containernya. Datanya aman di volume, selama volume tidak ikut
dihapus:

```bash
docker rm -f portainer
docker compose up -d
```

**`Bind for 0.0.0.0:9000 failed: port is already allocated`**
Port 9000 sudah dipakai proses lain. Ganti `PORTAINER_PORT` di `.env`.
