# Deploy eduall-academy (staging dan production)

Dokumen ini adalah checklist untuk menerapkan aplikasi `eduall-academy` ke server, dalam dua versi: staging dan production. Setiap langkah memakai kotak centang agar bisa ditandai saat dikerjakan. Untuk gambaran arsitektur, baca `docs/ARSITEKTUR.md`. Untuk penjelasan umum menambah project, baca `docs/MEMBUAT-PROJECT-BARU.md`.

## Ringkasan perbedaan

| | Staging | Production |
|---|---|---|
| Domain | `staging-academy.edu-all.com` | `academy.edu-all.com` (**konfirmasi dulu**, ganti bila berbeda) |
| Folder project | `eduall-academy-staging/` | `eduall-academy/` |
| Kode aplikasi | `eduall-academy-staging/src` | `eduall-academy/src` |
| Service compose | `php_staging_academy` | `php_academy` |
| Container | `php_staging_academy` | `php_academy` |
| Port host | `9103` | `9013` (port production terakhir yang terpakai adalah 9012) |
| Path di nginx | `/eduall-academy-staging` | `/eduall-academy` |
| Status di repo | Sudah disiapkan di branch `feat/eduall-academy` | Belum ada, ditambahkan di Bagian 4 |

Urutan pengerjaan: **Bagian 1** (sinkronisasi git, sekali saja), lalu **Bagian 3** (staging). Kerjakan **Bagian 4** (production) hanya setelah staging terverifikasi.

## Aturan penting selama proses

- [ ] Jangan jalankan `git add .`, `git add -A`, atau `git commit -a` di server. Tambahkan file satu per satu.
- [ ] Jangan jalankan `git reset --hard` atau `git checkout .` di server.
- [ ] Jangan memakai `docker-compose restart nginx` untuk menerapkan perubahan `docker-compose.yml`. `restart` tidak memasang mount baru. Pakai `docker-compose up -d --no-deps nginx`.
- [ ] Jalankan `nginx -t` sebelum setiap recreate nginx.
- [ ] Container PHP baru harus sudah berjalan **sebelum** nginx di-recreate. Nginx mencari alamat container saat start. Kalau containernya belum ada, nginx gagal start dan semua domain ikut mati.
- [ ] Kode aplikasi (`src`) harus sudah di-clone **sebelum** build dan sebelum container dinyalakan. Kalau tidak, Docker membuat folder `src` kosong milik `root`, dan `git clone` berikutnya gagal karena izin.
- [ ] Lakukan recreate nginx di jam sepi. Downtime semua situs sekitar beberapa detik.

---

## Bagian 1: Sinkronisasi git server ke GitHub (sekali saja)

Tujuannya menyamakan repo di server dengan `origin/main`, sehingga `git pull` berikutnya berjalan bersih. Bagian ini **tidak mengubah file konfigurasi atau container**. Folder `src` tiap aplikasi tidak tersentuh.

Latar belakangnya: di server ada 3 commit lokal yang belum di-push. Isinya hanya 6 gitlink `*/src` yang tidak sengaja ter-commit (tidak berisi kode, hanya hash), perubahan mode `nginx/queue.sh` (`chmod +x`), dan perubahan newline di `crm/docker-fpm.ini`.

### 1.1 Catat kondisi awal

- [x] Masuk ke server, lalu ke folder repo (`production`)
- [x] Catat container dan checksum file konfigurasi

  ```bash
  docker ps --format '{{.Names}} {{.Status}}' > ~/ps-before.txt
  md5sum nginx/*.conf docker-compose.yml > ~/md5-before.txt
  ```

- [x] Catat kode status semua domain sebagai pembanding

  ```bash
  for h in $(grep -h server_name nginx/default.conf | awk '{print $2}' | tr -d ';'); do
    echo -n "$h -> "; curl -s -o /dev/null -w '%{http_code}\n' -H "Host: $h" http://localhost/
  done | tee ~/http-before.txt
  ```

### 1.2 Periksa perubahan di dalam repo aplikasi

Folder `authorization/src`, `editing_v2/*/src`, `mentoring/*/src`, dan `staging-crm/src` adalah repo terpisah. Setelah sinkronisasi, repo induk tidak lagi menampilkan perubahan di dalamnya, jadi cek dan simpan hasilnya sekarang.

- [x] Simpan status tiap repo aplikasi

  ```bash
  for d in authorization/src editing_v2/back-end/src editing_v2/front-end/src \
           mentoring/back-end/src mentoring/front-end/src staging-crm/src; do
    echo "===== $d ====="
    git -C "$d" status -sb
    git -C "$d" diff --stat
  done > ~/cek-src-$(date +%F).txt 2>&1
  ```

- [x] Baca hasilnya. Perubahan yang berupa hotfix perlu dipindahkan ke repo aplikasinya (commit, lalu push atau PR)
- [x] Periksa isi `staging-crm/Dockerfile` dan `staging-crm/docker-fpm.ini`, pastikan tidak ada secret
- [x] Periksa isi `assistant/`, tentukan perlu di-commit atau di-ignore

### 1.3 Sinkronisasi

- [x] `git fetch origin`
- [x] Pastikan hanya ada dua perbedaan di luar folder `src`: mode `nginx/queue.sh` dan newline `crm/docker-fpm.ini`

  ```bash
  git diff --stat origin/main -- . ':(exclude)*/src' ':(exclude)*/*/src'
  ```

- [x] Buat cadangan: `git branch backup-server-$(date +%F)`
- [x] Buang 3 commit gitlink, file di disk tidak berubah: `git reset --mixed origin/main` (**jangan** `--hard`)
- [x] Tambahkan ke `.gitignore`

  ```gitignore
  .env
  */src/
  */*/src/
  elk-data/
  grafana-storage/
  loki_data/
  n8n_data/
  n8n_data_backup_*/
  redis-data/
  nginx/logs/
  ```

- [x] Stage file satu per satu

  ```bash
  git add .gitignore nginx/queue.sh crm/docker-fpm.ini \
          staging-crm/Dockerfile staging-crm/docker-fpm.ini
  ```

- [x] Jalankan `git status`: hanya file di atas yang ter-stage, tidak ada `.env` atau folder data
- [x] Commit dan push (butuh username dan Personal Access Token, karena remote memakai HTTPS)

  ```bash
  git commit -m "chore: sync server config, add staging-crm build files, ignore app src/data"
  git push origin main
  ```

### 1.4 Verifikasi

- [x] `git diff origin/main..main` kosong
- [x] Tidak ada file dan container yang berubah

  ```bash
  md5sum nginx/*.conf docker-compose.yml | diff - ~/md5-before.txt && echo "file tidak berubah"
  docker ps --format '{{.Names}} {{.Status}}' | diff - ~/ps-before.txt && echo "container tidak berubah"
  ```

---

## Bagian 2: Persiapan di lokal

Dikerjakan di komputer lokal, bukan di server. Bagian 1 harus sudah selesai, karena `origin/main` sekarang berisi commit sinkronisasi dari server (`.gitignore`, `staging-crm/`, dan perbaikan `nginx/queue.sh` serta `crm/docker-fpm.ini`).

### 2.1 Siapkan branch

Perubahan academy di lokal belum di-commit. Simpan dulu supaya `checkout` dan `rebase` tidak gagal.

- [x] Cek kondisi awal: `git status -sb`. Harus ada di `feat/eduall-academy`, dengan perubahan di `docker-compose.yml`, `nginx/default.conf`, dan folder `eduall-academy-staging/`
- [x] Simpan perubahan, termasuk file untracked

  ```bash
  git stash push -u -m "wip academy"
  git stash list
  ```

  `-u` diperlukan supaya `eduall-academy-staging/` dan `docs/deploy/` ikut tersimpan
- [x] Perbarui `main` dan rebase branch fitur

  ```bash
  git fetch origin
  git checkout main && git pull
  git checkout feat/eduall-academy
  git rebase origin/main      # atau: git merge origin/main
  ```

- [x] Kembalikan perubahan: `git stash pop`
- [x] Jika `stash pop` konflik, paling mungkin di `.gitignore`. Pertahankan **kedua** sisi (aturan dari server dan aturan lokal), lalu `git add .gitignore` dan `git stash drop`
- [x] Cek hasilnya: `git status -sb` tidak boleh menampilkan `<<<<<<<` atau status `UU`

### 2.2 Rapikan `nginx/default.conf`

- [x] Penutup blok academy staging berbunyi `# EDUALL ACADEMY STAGING END`
- [x] Baris pembuka `# EDUALL ACADEMY STAGING START` tidak memiliki spasi berlebih di akhir baris

  ```bash
  grep -n "EDUALL ACADEMY STAGING" nginx/default.conf | cat -A
  ```

  Hasil yang diharapkan: tepat dua baris (START dan END), masing-masing diakhiri `$` tanpa spasi sebelum `$`
- [x] Pastikan `server_name` academy staging hanya muncul sekali: `grep -c "staging-academy.edu-all.com" nginx/default.conf`
- [x] Pastikan blok academy tidak mengubah blok domain lain: `git diff nginx/default.conf` hanya berisi baris tambahan di antara penanda START dan END

### 2.3 Periksa `eduall-academy-staging/`

- [x] Folder berisi tepat dua file: `Dockerfile` dan `docker-fpm.ini`

  ```bash
  ls -la eduall-academy-staging/
  ```

- [x] Tidak ada secret (password, token, key, kredensial) di kedua file

  ```bash
  grep -nEi 'pass|secret|token|key|api|user|DB_|AWS_|@' eduall-academy-staging/*
  ```

  Tidak ada nilai yang tertulis langsung. Nilai sensitif harus lewat `.env` atau variabel
- [x] Tidak ada file lain yang ikut (`.env`, `*.key`, dump, atau `src/`)
- [x] Catatan versi PHP: `Dockerfile` academy memakai `php:8.3-fpm-alpine`, sedangkan project lain di repo ini memakai 8.2. Pastikan memang disengaja dan sesuai kebutuhan aplikasi (cek `composer.json`, bagian `require.php`, di repo aplikasi academy)

### 2.4 Periksa `docker-compose.yml`

- [x] Layanan academy baru memakai nama container yang sama dengan `fastcgi_pass` di `nginx/default.conf`
- [x] Volume `src` mengarah ke folder yang benar, dan folder tersebut **belum** dibuat di server (akan di-clone di bagian 3)
- [x] Mount baru untuk nginx (kalau ada) sesuai dengan path di `default.conf`
- [x] Validasi sintaks tanpa menjalankan apa pun

  ```bash
  docker compose config -q && echo "compose valid"
  ```

### 2.5 Commit

- [x] Stage file satu per satu, jangan `git add .`

  ```bash
  git add docker-compose.yml nginx/default.conf eduall-academy-staging/
  git status -sb
  ```

  Yang ter-stage hanya tiga item itu. `docs/deploy/` dan `list_of_commands_before_and_after_handover.txt` tidak ikut
- [x] Commit

  ```bash
  git commit -m "feat: add eduall academy staging"
  ```

- [x] (Opsional) Simpan dokumen panduan di commit terpisah agar PR academy tetap bersih

  ```bash
  git add docs/deploy/
  git commit -m "docs: add eduall academy deploy guide"
  ```

- [ ] Jangan commit `list_of_commands_before_and_after_handover.txt` kecuali memang dibutuhkan, karena kemungkinan berisi catatan internal

### 2.6 Push dan PR

- [ ] Push branch: `git push -u origin feat/eduall-academy`
- [ ] Buat PR ke `main`. Pastikan daftar file di PR hanya `docker-compose.yml`, `nginx/default.conf`, dan `eduall-academy-staging/*` (ditambah `docs/deploy/` bila ikut)
- [ ] Review, lalu merge
- [ ] Setelah merge, `git checkout main && git pull`, dan `git log --oneline -3` menampilkan commit academy

---

## Bagian 3: Deploy staging (`staging-academy.edu-all.com`)

### 3.1 Persiapan di server

- [ ] Backup di luar repo

  ```bash
  mkdir -p ~/backup-$(date +%F)
  cp -a nginx docker-compose.yml ~/backup-$(date +%F)/
  ```

- [ ] Clone kode aplikasi **sebelum** build

  ```bash
  git clone <url-repo-academy> eduall-academy-staging/src
  ```

- [ ] Siapkan `.env` aplikasi untuk lingkungan staging (database staging, `APP_ENV=staging`) dan dependensi (`composer install`, dll.)
- [ ] Pastikan `git status` repo induk bersih untuk file yang di-track, lalu tarik perubahan

  ```bash
  git pull origin main
  ```

- [ ] `eduall-academy-staging/Dockerfile` dan `docker-fpm.ini` ada setelah pull

Setelah `git pull`, nginx yang sedang berjalan tetap memakai konfigurasi lama sampai di-recreate. Situs lain tidak terganggu pada tahap ini.

### 3.2 Container PHP (tidak memengaruhi aplikasi lain)

- [ ] Build dan jalankan

  ```bash
  docker-compose up -d --build php_staging_academy
  ```

- [ ] `docker-compose ps php_staging_academy`: status `Up`
- [ ] `docker-compose logs --tail=50 php_staging_academy`: tidak ada error

### 3.3 Uji konfigurasi nginx tanpa menyentuh production

- [ ] Cek sintaks

  ```bash
  docker-compose run --rm --no-deps nginx nginx -t
  ```

  Hasil harus `syntax is ok` dan `test is successful`.

- [ ] Jalankan nginx uji di port 8081, lalu uji domain baru dan beberapa domain lama

  ```bash
  docker-compose run --rm --no-deps -d --name nginx_test -p 8081:80 nginx nginx -g 'daemon off;'
  curl -i -H 'Host: staging-academy.edu-all.com' http://localhost:8081/health
  curl -I -H 'Host: timesheet.edu-all.com' http://localhost:8081/
  curl -I -H 'Host: crm.edu-all.com' http://localhost:8081/
  docker rm -f nginx_test
  ```

  Perintah `nginx -g 'daemon off;'` di akhir sengaja menimpa `CMD` bawaan. `CMD` asli menjalankan `cron`, sehingga cron di container uji akan menjalankan job `queue.sh` untuk kedua kalinya.

- [ ] `/health` menjawab `OK`, domain lama menjawab seperti biasa

### 3.4 Recreate nginx

- [ ] `docker-compose up -d --no-deps nginx`
- [ ] `docker ps | grep nginx`: status `Up`
- [ ] Jalankan ulang loop kode status dan bandingkan dengan sebelum perubahan

  ```bash
  for h in $(grep -h server_name nginx/default.conf | awk '{print $2}' | tr -d ';'); do
    echo -n "$h -> "; curl -s -o /dev/null -w '%{http_code}\n' -H "Host: $h" http://localhost/
  done | diff - ~/http-before.txt
  ```

  Hanya `staging-academy.edu-all.com` yang boleh berbeda (muncul sebagai baris baru).

### 3.5 Domain dan HTTPS (Route 53)

Nginx di repo ini tidak menangani TLS. Sertifikat diurus di sisi AWS (lihat `docs/ARSITEKTUR.md`). Karena itu domain baru perlu dicakup di sana.

- [ ] Buka record `staging.edu-all.com` di Route 53 dan catat polanya (Alias ke load balancer atau A ke IP)
- [ ] Sertifikat ACM mencakup `staging-academy.edu-all.com`, misalnya lewat wildcard `*.edu-all.com`. Kalau tidak, tambahkan domain ke sertifikat
- [ ] Kalau load balancer memakai aturan per host, tambahkan aturan untuk domain baru
- [ ] Buat record `staging-academy.edu-all.com` dengan target yang sama seperti domain staging lain
- [ ] Tunggu DNS menyebar: `dig +short staging-academy.edu-all.com`
- [ ] Uji dari luar: `curl -I https://staging-academy.edu-all.com/health`
- [ ] Buka aplikasi di browser, cek halaman utama dan login

### 3.6 Rollback staging

Kalau ada domain lain yang terdampak setelah recreate nginx:

```bash
cp -a ~/backup-<tanggal>/nginx/. nginx/
cp ~/backup-<tanggal>/docker-compose.yml .
docker-compose up -d --no-deps nginx
```

Karena `docker-compose.yml` ikut dikembalikan, mount academy dan `depends_on`-nya hilang, sehingga nginx tidak lagi mencari container academy.

---

## Bagian 4: Deploy production (`academy.edu-all.com`)

Kerjakan setelah staging berjalan baik. Production belum ada di repo, jadi service compose, folder, dan blok nginx perlu ditambahkan terlebih dahulu.

### 4.1 Prasyarat

- [ ] Staging sudah terverifikasi (Bagian 3 selesai)
- [ ] Domain production sudah dikonfirmasi. Dokumen ini memakai `academy.edu-all.com`. Kalau berbeda, ganti di semua tempat
- [ ] Port `9013` belum terpakai: `grep -n '"9013' docker-compose.yml` tidak menampilkan apa pun
- [ ] Database production siap (RDS) dan security group mengizinkan koneksi dari server ini
- [ ] File `.env` production sudah disiapkan: `APP_ENV=production`, `APP_DEBUG=false`, kredensial production. Jangan memakai kredensial staging
- [ ] Kalau aplikasi butuh scheduler atau queue worker, tentukan penanganannya. Pola cron di repo ini dijelaskan di bagian cron dan queue pada `docs/ARSITEKTUR.md`

### 4.2 Perubahan di lokal (branch baru, lalu PR)

- [ ] Buat branch: `git checkout main && git pull && git checkout -b feat/eduall-academy-production`
- [ ] Buat folder dan salin file build dari staging

  ```bash
  mkdir eduall-academy
  cp eduall-academy-staging/Dockerfile eduall-academy/Dockerfile
  cp eduall-academy-staging/docker-fpm.ini eduall-academy/docker-fpm.ini
  sed -i 's/eduall-academy-staging/eduall-academy/g' eduall-academy/Dockerfile
  ```

- [ ] Periksa `eduall-academy/Dockerfile`: `WORKDIR` dan `COPY` menunjuk ke `/eduall-academy`
- [ ] Sesuaikan `eduall-academy/docker-fpm.ini` untuk beban production. Salinan dari staging memakai `memory_limit = 512M`, sedangkan `crm` memakai 1024M
- [ ] Tambahkan service di `docker-compose.yml`, di bawah `php_staging_academy`

  ```yaml
  php_academy:
    build:
      context: ./eduall-academy
      dockerfile: Dockerfile
    container_name: php_academy
    volumes:
      - ./eduall-academy/src:/eduall-academy
      - ./eduall-academy/docker-fpm.ini:/usr/local/etc/php/conf.d/docker-fpm.ini
    networks:
      - app-network
    ports:
      - "9013:9000"
  ```

- [ ] Tambahkan mount di service `nginx`, di bawah mount `eduall-academy-staging/src`

  ```yaml
      - ./eduall-academy/src:/eduall-academy
  ```

- [ ] Tambahkan di `depends_on` service `nginx`

  ```yaml
      - php_academy
  ```

- [ ] Tambahkan blok server di `nginx/default.conf`, di bawah blok academy staging

  ```nginx
  # EDUALL ACADEMY START
      server {
          listen 80;
          server_name academy.edu-all.com;

          root /eduall-academy/public;
          index index.php index.html;

          server_tokens off;

          # Security Headers
          add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
          add_header Content-Security-Policy "default-src 'self' https: data: blob: 'unsafe-inline' 'unsafe-eval';" always;
          add_header X-Frame-Options "SAMEORIGIN" always;
          add_header X-Content-Type-Options "nosniff" always;
          add_header Referrer-Policy "strict-origin-when-cross-origin" always;
          add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
          fastcgi_hide_header X-Powered-By;

          # Serve static files directly
          location / {
              try_files $uri $uri/ /index.php?$query_string;
          }

          # Laravel health check
          location /health {
              return 200 'OK';
              add_header Content-Type text/plain;
          }

          # PHP-FPM handling
          location ~ \.php$ {
              try_files $uri =404;
              fastcgi_split_path_info ^(.+\.php)(/.+)$;

              fastcgi_pass php_academy:9000;
              fastcgi_index index.php;
              include fastcgi_params;

              fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
              fastcgi_param PATH_INFO $fastcgi_path_info;

              # Supaya Laravel tahu request asli HTTPS
              fastcgi_param HTTPS $http_x_forwarded_proto;
              fastcgi_param HTTP_X_FORWARDED_PROTO $http_x_forwarded_proto;

              fastcgi_connect_timeout 14400;
              fastcgi_send_timeout 14400;
              fastcgi_read_timeout 14400;
          }

          # Deny access to hidden files
          location ~ /\.(?!well-known).* {
              deny all;
          }
      }
  # EDUALL ACADEMY END
  ```

- [ ] `*/src/` di `.gitignore` sudah mencakup `eduall-academy/src`. Pastikan `git status` tidak menampilkan folder `src`
- [ ] Commit, buat PR ke `main`, review, lalu merge

### 4.3 Persiapan di server

- [ ] Backup di luar repo

  ```bash
  mkdir -p ~/backup-prod-$(date +%F)
  cp -a nginx docker-compose.yml ~/backup-prod-$(date +%F)/
  ```

- [ ] Catat ulang kondisi awal (`ps-before.txt`, `md5-before.txt`, `http-before.txt`) seperti di Bagian 1.1
- [ ] Clone kode aplikasi **sebelum** build

  ```bash
  git clone <url-repo-academy> eduall-academy/src
  ```

  Pastikan yang di-checkout adalah branch atau tag rilis production, bukan branch staging.

- [ ] Siapkan `.env` production dan dependensi (`composer install --no-dev --optimize-autoloader`, dll.)
- [ ] Jalankan migrasi database hanya setelah backup database production dibuat
- [ ] `git status` repo induk bersih untuk file yang di-track, lalu `git pull origin main`
- [ ] `eduall-academy/Dockerfile` dan `docker-fpm.ini` ada setelah pull

### 4.4 Container PHP

- [ ] `docker-compose up -d --build php_academy`
- [ ] `docker-compose ps php_academy`: status `Up`
- [ ] `docker-compose logs --tail=50 php_academy`: tidak ada error

### 4.5 Uji konfigurasi nginx tanpa menyentuh production

- [ ] Cek sintaks: `docker-compose run --rm --no-deps nginx nginx -t`
- [ ] Jalankan nginx uji di port 8081

  ```bash
  docker-compose run --rm --no-deps -d --name nginx_test -p 8081:80 nginx nginx -g 'daemon off;'
  curl -i -H 'Host: academy.edu-all.com' http://localhost:8081/health
  curl -I -H 'Host: staging-academy.edu-all.com' http://localhost:8081/health
  curl -I -H 'Host: timesheet.edu-all.com' http://localhost:8081/
  curl -I -H 'Host: crm.edu-all.com' http://localhost:8081/
  docker rm -f nginx_test
  ```

- [ ] Semua domain menjawab normal

### 4.6 Recreate nginx

- [ ] Lakukan di jam sepi
- [ ] `docker-compose up -d --no-deps nginx`
- [ ] `docker ps | grep nginx`: status `Up`
- [ ] Bandingkan kode status semua domain dengan `~/http-before.txt` (loop yang sama seperti di 3.4). Hanya `academy.edu-all.com` yang boleh berbeda
- [ ] Pantau log beberapa menit: `docker-compose logs -f --tail=50 nginx php_academy`

### 4.7 Domain dan HTTPS (Route 53)

- [ ] Sertifikat ACM mencakup `academy.edu-all.com` (wildcard `*.edu-all.com` sudah cukup bila ada)
- [ ] Kalau load balancer memakai aturan per host, tambahkan aturan untuk domain production
- [ ] Buat record `academy.edu-all.com` dengan target yang sama seperti domain production lain, misalnya `edu-all.com`
- [ ] Pertimbangkan menurunkan TTL record sebelum perubahan agar mudah ditarik kembali
- [ ] Tunggu DNS menyebar: `dig +short academy.edu-all.com`
- [ ] Uji dari luar: `curl -I https://academy.edu-all.com/health`
- [ ] Buka di browser, cek halaman utama, login, dan satu alur utama aplikasi
- [ ] Pastikan tidak ada error di log aplikasi (`storage/logs` di dalam `eduall-academy/src`)

### 4.8 Rollback production

Kalau ada domain lain yang terdampak setelah recreate nginx:

```bash
cp -a ~/backup-prod-<tanggal>/nginx/. nginx/
cp ~/backup-prod-<tanggal>/docker-compose.yml .
docker-compose up -d --no-deps nginx
```

Kalau hanya academy yang bermasalah, cukup tarik kembali record DNS `academy.edu-all.com` di Route 53. Container `php_academy` bisa dihentikan dengan `docker-compose stop php_academy` setelah nginx dikembalikan.

---

## Bagian 5: Pembersihan dan tindak lanjut

- [ ] `git status` di server bersih (kecuali `assistant/` bila belum diputuskan)
- [ ] Pindahkan hotfix dari repo aplikasi (`editing_v2/back-end`, `mentoring/back-end`, `staging-crm`) ke GitHub repo aplikasinya
- [ ] Pastikan container `nginx_test` sudah tidak ada: `docker ps -a | grep nginx_test`
- [ ] Setelah semua stabil beberapa hari, hapus branch cadangan (`git branch -D backup-server-<tanggal>`) dan folder `~/backup-*`
- [ ] Perbarui `docs/OPERASIONAL.md` dan `docs/MEMBUAT-PROJECT-BARU.md` bila ada langkah yang berubah, misalnya catatan "port production terakhir" (menjadi 9013 setelah production academy aktif) dan "staging di 9100 sampai 9103"
- [ ] Tambahkan dokumen ini ke tabel di `docs/README.md`
