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
- [ ] Jangan menaruh token di URL remote (`https://<token>@github.com/...`) dan jangan menyimpan kredensial di `~/.git-credentials`. Akses repo aplikasi dari server memakai SSH (lihat catatan akses repo di 3.1).
- [ ] Jangan memakai user `admin` RDS untuk aplikasi. `admin` hanya untuk membuat database dan user. Setiap aplikasi memakai user sendiri yang hanya punya akses ke database-nya.
- [ ] Jangan jalankan `composer update` dan `composer setup` di server. Pakai `composer install --no-dev --optimize-autoloader` agar versi paket sama persis dengan `composer.lock`.
- [ ] Jangan jalankan `php artisan optimize` (atau `config:cache`) sebagai user yang tidak bisa membaca `.env`. Cache config yang terbentuk akan kosong, dan semua halaman error 500. Pastikan `www-data` bisa membaca `.env` (lihat 3.2) sebelum memakai `-u www-data`.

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
- [x] Catatan versi PHP: `Dockerfile` academy memakai `php:8.4-fpm-alpine`, sedangkan project lain di repo ini memakai 8.2. Pastikan memang disengaja dan sesuai kebutuhan aplikasi

  Jangan hanya melihat `require.php` di `composer.json`. Yang menentukan adalah paket yang terkunci di `composer.lock`. Pada aplikasi academy, `composer.json` menulis `"php": "^8.3"`, tetapi `composer.lock` dibuat di PHP 8.5 dan mengunci paket yang butuh PHP 8.4 atau lebih baru (Symfony 8.1.x `>=8.4.1`, Pest 5 dan PHPUnit 13 `>=8.4`). Dengan image 8.3, `composer install` gagal dengan pesan `requires php >=8.4.1`.

  Cara cek versi minimum yang sebenarnya, dijalankan di folder aplikasi:

  ```bash
  python3 -c "import json;l=json.load(open('composer.lock'));print(sorted({p['require']['php'] for k in ('packages','packages-dev') for p in l[k] if 'php' in p.get('require',{})}))"
  ```

  Atau, setelah container berjalan, `docker exec php_staging_academy composer check-platform-reqs`.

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

- [x] Push branch: `git push -u origin feat/eduall-academy`
- [x] Buat PR ke `main`. Pastikan daftar file di PR hanya `docker-compose.yml`, `nginx/default.conf`, dan `eduall-academy-staging/*` (ditambah `docs/deploy/` bila ikut)
- [x] Review, lalu merge
- [x] Setelah merge, `git checkout main && git pull`, dan `git log --oneline -3` menampilkan commit academy

---

## Bagian 3: Deploy staging (`staging-academy.edu-all.com`)

### 3.1 Persiapan di server

- [x] Backup di luar repo

  ```bash
  mkdir -p ~/backup-$(date +%F)
  cp -a nginx docker-compose.yml ~/backup-$(date +%F)/
  ```

- [x] Clone kode aplikasi **sebelum** build, lewat SSH (lihat catatan akses repo di bawah)

  ```bash
  git clone git@github.com:Edu-ALL/eduall-academy.git eduall-academy-staging/src
  ```

  Pastikan `eduall-academy-staging/src` belum ada atau kosong, dan dimiliki `ec2-user`.

- [x] Buat database dan user khusus di RDS (lihat catatan database di bawah)
- [ ] Uji login user database dari server, sebelum build container
- [ ] `.env` dan dependensi disiapkan di 3.2, **setelah** container berjalan. Jangan buat `.env` sebelum build, karena `COPY ./src` di `Dockerfile` ikut menyalinnya ke dalam image
- [x] Pastikan `git status` repo induk bersih untuk file yang di-track, lalu tarik perubahan

  ```bash
  git pull origin main
  ```

- [x] `eduall-academy-staging/Dockerfile` dan `docker-fpm.ini` ada setelah pull

Setelah `git pull`, nginx yang sedang berjalan tetap memakai konfigurasi lama sampai di-recreate. Situs lain tidak terganggu pada tahap ini.

#### Catatan akses repo (SSH)

Kondisi awal di server: tidak ada kunci SSH (`~/.ssh` hanya berisi `authorized_keys`) dan tidak ada credential helper. Repo aplikasi lain memakai fine-grained token yang tertanam di URL remote (`https://github_pat_...@github.com/...`), tersimpan teks biasa di `.git/config` masing-masing repo. Token itu hanya mencakup repo masing-masing, sehingga `git clone` `eduall-academy` ditolak:

```
remote: Write access to repository not granted.
fatal: unable to access '...': The requested URL returned error: 403
```

Pesan itu menyesatkan: clone hanya butuh akses baca, tetapi token yang dipakai tidak punya izin atas repo tersebut. Solusi yang dipakai: **satu kunci SSH khusus server** yang didaftarkan di akun perusahaan `all-inedu`.

- [x] Buat kunci khusus server (tanpa passphrase, karena dipakai otomatis)

  ```bash
  ssh-keygen -t ed25519 -f ~/.ssh/github_company -C "server-eduall-production" -N ""
  chmod 600 ~/.ssh/github_company
  cat ~/.ssh/github_company.pub
  ```

- [x] Daftarkan kunci **publik** di GitHub, login sebagai `all-inedu`: Settings, SSH and GPG keys, New SSH key. Jika organisasi memakai SAML SSO, klik Configure SSO di samping kunci dan otorisasi `Edu-ALL`
- [x] Arahkan SSH di server ke kunci itu

  ```bash
  cat >> ~/.ssh/config <<'EOF'
  Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_company
    IdentitiesOnly yes
  EOF
  chmod 600 ~/.ssh/config
  ```

- [x] Tes. Jawab `yes` untuk prompt host key; fingerprint ED25519 yang benar adalah `SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU`

  ```bash
  ssh -T git@github.com
  ```

  Hasil yang diharapkan: `Hi all-inedu! You've successfully authenticated, but GitHub does not provide shell access.`

Risiko yang diketahui dan diterima: `all-inedu` berstatus **Owner** organisasi, sehingga kunci itu punya akses luas. Pengamannya:

- 2FA aktif di `all-inedu`
- kunci privat hanya ada di server, izin `600`, jangan disalin
- hanya dipakai untuk `clone` dan `pull`, jangan `push` dari server dengan kunci ini
- jika server dirusak atau diganti, **segera hapus kunci itu** di GitHub (Settings, SSH and GPG keys, akun `all-inedu`)

Alternatif yang lebih aman dan dicatat sebagai tindak lanjut di Bagian 5: akun mesin khusus (anggota biasa di tim `server-readonly` dengan role Read) atau deploy key per repo. Token pribadi yang dipakai sementara untuk `git push` dari server harus dihapus di GitHub setelah selesai.

#### Catatan database (RDS)

Instance RDS yang sudah ada dipakai bersama. Engine MySQL; staging dan production berada di instance yang sama dengan penamaan `stag_*` dan `prod_*` (contoh `stag_crm`, `prod_crm`). Konsol AWS tidak bisa membuat database di dalam instance yang sudah ada. Database dibuat dengan SQL lewat klien (DBX, DBeaver, atau `mysql`) yang terhubung ke RDS. Koneksi ke RDS biasanya hanya bisa dari dalam VPC, jadi dari laptop pakai SSH tunnel lewat server EC2.

- [x] Login sebagai `admin` (hanya untuk membuat), pastikan koneksi yang dipilih benar karena instance ini juga memuat database production
- [x] Buat database dan user khusus

  ```sql
  CREATE DATABASE stag_academy CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
  CREATE USER 'stag_academy'@'10.0.%' IDENTIFIED BY '<password-kuat>';
  GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, DROP, INDEX, REFERENCES
    ON stag_academy.* TO 'stag_academy'@'10.0.%';
  ```

  - Host `10.0.%` mencakup IP server (`10.0.10.67`). Jika koneksi ditolak (`Access denied for user ... @ '<ip>'`), sesuaikan host dengan IP di pesan error, atau pakai `'%'` seperti user lain
  - Hak akses hanya pada `stag_academy.*`, bukan `ALL PRIVILEGES` dan bukan `*.*`
  - Password acak (`openssl rand -base64 24`), hanya disimpan di `.env` server
  - Jangan memakai `admin` atau `import` untuk aplikasi. `import` hanya punya `SELECT` untuk keperluan impor dan tidak boleh diubah
- [ ] Verifikasi di klien SQL

  ```sql
  SHOW DATABASES LIKE 'stag_academy';
  SHOW GRANTS FOR 'stag_academy'@'10.0.%';
  ```

- [ ] Uji login dari server, jalur yang sama dengan yang dipakai aplikasi

  ```bash
  docker run --rm -it mysql:8 mysql -h <endpoint-rds> -u stag_academy -p stag_academy \
    -e 'SELECT CURRENT_USER(), DATABASE(), @@version;'
  docker run --rm -it mysql:8 mysql -h <endpoint-rds> -u stag_academy -p -e 'SHOW DATABASES;'
  ```

  Perintah kedua hanya boleh menampilkan `information_schema` dan `stag_academy`. Jika database production ikut muncul, hak akses terlalu luas
- Cara membaca error: `timed out` berarti security group RDS belum mengizinkan `3306` dari server. `Access denied ... @ '<ip>'` berarti password salah atau host user tidak cocok. `Unknown database` berarti nama database salah

### 3.2 Container PHP (tidak memengaruhi aplikasi lain)

- [x] Build dan jalankan

  ```bash
  docker-compose up -d --build php_staging_academy
  ```

- [x] `docker-compose ps php_staging_academy`: status `Up`
- [x] `docker-compose logs --tail=50 php_staging_academy`: tidak ada error
- [x] Versi PHP di container sesuai (harus 8.4.x): `docker exec php_staging_academy php -v`
- [x] Port `9103` ikut terbuka ke host (`0.0.0.0:9103->9000`). Nginx tidak membutuhkannya karena memakai jaringan internal. Pastikan security group EC2 tidak mengizinkan `9103` dari luar (lihat Bagian 5)

#### Aplikasi: `.env`, dependensi, migrasi

Dikerjakan setelah container `Up`. `composer` ada di dalam container, bukan di host. Jalankan sebagai user host (`-u $(id -u):$(id -g)`) agar file hasilnya dimiliki `ec2-user`, atau masuk dengan `docker exec -it -u $(id -u):$(id -g) -e HOME=/tmp -e COMPOSER_HOME=/tmp/composer php_staging_academy bash`.

- [x] Buat `.env` dari contoh, lalu isi

  ```bash
  cp eduall-academy-staging/src/.env.example eduall-academy-staging/src/.env
  chmod 640 eduall-academy-staging/src/.env
  sudo chgrp 82 eduall-academy-staging/src/.env
  nano eduall-academy-staging/src/.env
  ```

  Mode `640` dengan pemilik `ec2-user` membuat `.env` tidak bisa dibaca user `www-data` di dalam container. `www-data` di image PHP Alpine bergrup `82`, jadi `chgrp 82` memberi hak baca hanya kepada grup itu, tanpa membuka `.env` untuk semua user di server. Cek:

  ```bash
  docker exec php_staging_academy id www-data        # uid=82 gid=82
  docker exec -u www-data php_staging_academy sh -c 'test -r .env && echo "www-data BISA baca" || echo "www-data TIDAK BISA baca"'
  ```

  Hasilnya harus `www-data BISA baca`. Setelah mengedit `.env` dengan `nano`, cek lagi, karena beberapa editor membuat file baru dan mereset grup

  ```
  APP_ENV=staging
  APP_DEBUG=false
  APP_URL=https://staging-academy.edu-all.com

  DB_CONNECTION=mysql
  DB_HOST=<endpoint-rds>
  DB_PORT=3306
  DB_DATABASE=stag_academy
  DB_USERNAME=stag_academy
  DB_PASSWORD=<password>

  SESSION_DRIVER=database
  CACHE_STORE=database
  QUEUE_CONNECTION=database

  ODOO_DRIVER=http
  ODOO_ENDPOINT=<...>
  ODOO_API_KEY=<...>
  ODOO_COMPANY_ID=<...>
  ```

  `.env.example` memakai `ODOO_DRIVER=log`: lead hanya ditulis ke log dan tidak terkirim ke Odoo. Pastikan `http` untuk lingkungan yang menerima lead. Aplikasi ini tidak menyimpan lead di database (lead dikirim ke Odoo); database hanya menyimpan session, cache, dan queue
- [x] Pastikan hasil build frontend sudah ada. `public/build` ter-track di git, jadi tidak perlu `npm run build` di server

  ```bash
  ls eduall-academy-staging/src/public/build/manifest.json
  ls eduall-academy-staging/src/public/hot    # harus: No such file
  ```

  Jika `manifest.json` tidak ada, Laravel error 500 (Vite manifest not found). Jika `public/hot` ada, Laravel memuat aset dari dev server. Setiap perubahan frontend harus di-build di lokal dan hasil `public/build` di-commit
- [x] Pasang dependensi

  ```bash
  docker exec -u $(id -u):$(id -g) -e HOME=/tmp -e COMPOSER_HOME=/tmp/composer \
    php_staging_academy composer install --no-dev --optimize-autoloader --no-interaction
  ```

  `install`, bukan `update`: memasang persis versi di `composer.lock`. `--no-dev` karena Pest, PHPUnit, Boost, dan Pail tidak dibutuhkan di server
- [x] Kunci aplikasi, migrasi, cache, lalu izin. `chown` harus **terakhir**, karena perintah `artisan` berjalan sebagai user lain dan membuat file di `storage` dan `bootstrap/cache`

  ```bash
  docker exec php_staging_academy php artisan key:generate --force
  docker exec php_staging_academy php artisan migrate --force
  docker exec php_staging_academy php artisan optimize
  docker exec php_staging_academy chown -R www-data:www-data storage bootstrap/cache
  ```

  `chown` dijalankan sebagai root dari host (bukan dari shell `-u` user host). Tanpa `chown`, PHP-FPM (`www-data`) tidak bisa menulis session dan log, dan halaman error 500

  Untuk perintah `artisan` berikutnya (update aplikasi), boleh memakai `-u www-data` supaya file cache langsung dimiliki `www-data` dan `chown` tidak perlu diulang, **dengan syarat** `.env` bisa dibaca `www-data` (cek di langkah `.env`). Kalau tidak, `optimize` menyimpan config tanpa nilai `.env` (lihat tabel masalah di bawah). Untuk `key:generate`, jalankan sebagai user host (`-u $(id -u):$(id -g)`), karena `www-data` tidak boleh menulis `.env`
- [x] Verifikasi

  ```bash
  docker exec php_staging_academy php artisan migrate:status
  docker exec php_staging_academy php artisan db:show
  ```

  Semua migration berstatus `Ran`. Setiap kali `.env` diubah, jalankan `php artisan optimize:clear` lalu `optimize` lagi

Masalah yang sudah pernah muncul:

| Gejala | Penyebab | Solusi |
|---|---|---|
| `composer install`: `requires php >=8.4.1 -> your php version (8.3.x) does not satisfy` | `composer.lock` dibuat di PHP 8.5 dan mengunci paket yang butuh PHP 8.4+, sedangkan image masih 8.3 | Gunakan image `php:8.4-fpm-alpine`, build ulang, ulangi `composer install` |
| `git clone`: `Write access to repository not granted` (403) | Token yang dipakai tidak mencakup repo `eduall-academy` | Clone lewat SSH (catatan akses repo di 3.1) |
| Halaman 500 setelah deploy | `storage` atau `bootstrap/cache` dimiliki root, atau `.env`/session belum benar | `chown` ke `www-data`, cek `storage/logs/laravel.log` |
| Halaman 500, log: `No application encryption key has been specified` (disusul `Cannot modify header information - headers already sent`, yang hanya akibat lanjutan). Log memakai channel `production.ERROR` padahal `.env` berisi `APP_ENV=staging`, dan `APP_KEY` di `.env` terisi | `php artisan optimize` dijalankan sebagai `www-data` saat `.env` (mode `640`, milik `ec2-user`) tidak bisa dibaca `www-data`. Config tersimpan di cache tanpa nilai `.env`: `APP_ENV` jatuh ke `production`, `APP_KEY` kosong. Sebelumnya tidak terlihat karena `optimize` dijalankan sebagai root | Beri grup `82` hak baca, lalu bangun ulang cache (lihat di bawah). Jangan `key:generate`, kuncinya sudah ada |

Perbaikan kasus `No application encryption key`:

```bash
# 1. Konfirmasi: www-data tidak bisa baca .env, tetapi APP_KEY di file terisi
ls -ln eduall-academy-staging/src/.env
docker exec -u www-data php_staging_academy sh -c 'test -r .env && echo "BISA baca" || echo "TIDAK BISA baca"'
grep -q '^APP_KEY=.\+' eduall-academy-staging/src/.env && echo "APP_KEY terisi" || echo "APP_KEY KOSONG"

# 2. Beri grup 82 (www-data) hak baca
sudo chgrp 82 eduall-academy-staging/src/.env
chmod 640 eduall-academy-staging/src/.env

# 3. Bangun ulang cache config
docker exec -u www-data php_staging_academy php artisan optimize:clear
docker exec -u www-data php_staging_academy php artisan optimize

# 4. Verifikasi
curl -s -o /dev/null -w '%{http_code}\n' https://staging-academy.edu-all.com/en
docker exec php_staging_academy php artisan about --only=environment
```

Hasil yang diharapkan: `200`, environment `staging`, debug mati. Kalau `APP_KEY` di `.env` ternyata kosong, jalankan `key:generate --force` sebagai user host, lalu ulangi langkah 3. Kalau `optimize` gagal menulis ke `bootstrap/cache` atau `storage`, jalankan `chown -R www-data:www-data storage bootstrap/cache` (sebagai root) lalu ulangi.

Gejala yang sama (500 dengan `production.ERROR` padahal `.env` benar) bisa muncul untuk nilai lain, bukan hanya `APP_KEY`. Penyebabnya sama: cache config dibuat tanpa bisa membaca `.env`. Cek cepat: `docker exec php_staging_academy php artisan about --only=environment` menampilkan environment `production` padahal seharusnya `staging`.

### 3.3 Uji konfigurasi nginx tanpa menyentuh production

- [x] Cek sintaks

  ```bash
  docker-compose run --rm --no-deps nginx nginx -t
  ```

  Hasil harus `syntax is ok` dan `test is successful`.

- [x] Jalankan nginx uji di port 8081, lalu uji domain baru dan beberapa domain lama

  ```bash
  docker-compose run --rm --no-deps -d --name nginx_test -p 8081:80 nginx nginx -g 'daemon off;'
  curl -i -H 'Host: staging-academy.edu-all.com' http://localhost:8081/health
  curl -I -H 'Host: timesheet.edu-all.com' http://localhost:8081/
  curl -I -H 'Host: crm.edu-all.com' http://localhost:8081/
  docker rm -f nginx_test
  ```

  Perintah `nginx -g 'daemon off;'` di akhir sengaja menimpa `CMD` bawaan. `CMD` asli menjalankan `cron`, sehingga cron di container uji akan menjalankan job `queue.sh` untuk kedua kalinya.

- [x] `/health` menjawab `OK`, domain lama menjawab seperti biasa

### 3.4 Recreate nginx

- [x] `docker-compose up -d --no-deps nginx`
- [x] `docker ps | grep nginx`: status `Up`
- [x] Jalankan ulang loop kode status dan bandingkan dengan sebelum perubahan

  ```bash
  for h in $(grep -h server_name nginx/default.conf | awk '{print $2}' | tr -d ';'); do
    echo -n "$h -> "; curl -s -o /dev/null -w '%{http_code}\n' -H "Host: $h" http://localhost/
  done | diff - ~/http-before.txt
  ```

  Hanya `staging-academy.edu-all.com` yang boleh berbeda (muncul sebagai baris baru).

### 3.5 Domain dan HTTPS (Route 53)

Nginx di repo ini tidak menangani TLS. Sertifikat diurus di sisi AWS (lihat `docs/ARSITEKTUR.md`): TLS selesai di Application Load Balancer, lalu request diteruskan ke nginx lewat port 80 dengan header `X-Forwarded-Proto`. Karena itu domain baru perlu dicakup di sana, dan DNS-nya mengarah ke load balancer, bukan ke IP server.

- [x] Buka record staging yang sudah ada di Route 53 dan catat polanya. Pola yang dipakai: **A, Alias ke Application Load Balancer** (lihat pengaturan di bawah)
- [x] Sertifikat ACM mencakup `staging-academy.edu-all.com`, misalnya lewat wildcard `*.edu-all.com`. Kalau tidak, tambahkan domain ke sertifikat
- [x] Kalau load balancer memakai aturan per host, tambahkan aturan untuk domain baru. Kalau semua host diteruskan ke satu target group, tidak perlu menambah apa pun, karena nginx memilih aplikasi dari header `Host`
- [x] Buat record `staging-academy.edu-all.com` dengan pengaturan di bawah
- [x] Tunggu DNS menyebar: `dig +short staging-academy.edu-all.com` (kalau `dig` tidak ada, `getent hosts staging-academy.edu-all.com` atau `curl` sudah cukup)
- [x] Uji dari luar

  ```bash
  curl -s -o /dev/null -w '%{http_code}\n' https://staging-academy.edu-all.com/health
  curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' https://staging-academy.edu-all.com/
  ```

  Hasil yang diharapkan: `/health` menjawab `200`, dan `/` menjawab `302` ke `https://staging-academy.edu-all.com/en`. Untuk uji status, jangan pakai `curl -i` atau `-I` penuh karena cookie ikut tertampil
- [x] Periksa alamat aset di HTML semuanya `https://staging-academy.edu-all.com/...` (tidak ada `http://` atau `localhost`), lalu pastikan semua aset menjawab `200`

  ```bash
  curl -s https://staging-academy.edu-all.com/en \
    | grep -oE '(src|href)="https://staging-academy[^"]+"' \
    | sed -E 's/^(src|href)="//; s/"$//' | sort -u \
    | while read u; do c=$(curl -s -o /dev/null -w '%{http_code}' "$u"); [ "$c" != 200 ] && echo "$c $u"; done
  echo selesai
  ```

  Hanya `selesai` yang tercetak berarti semua aset `200`
- [x] Buka aplikasi di browser, cek halaman utama dan kirim satu form uji

#### Pengaturan record di Route 53

Hosted zone `edu-all.com` → Create record (atau Edit record):

| Kolom | Nilai |
|---|---|
| Record name | `staging-academy` (menjadi `staging-academy.edu-all.com`) |
| Record type | `A` (Routes traffic to an IPv4 address and some AWS resources) |
| Alias | Aktif |
| Route traffic to | Alias to Application and Classic Load Balancer |
| Region | Asia Pacific (Jakarta), `ap-southeast-3` |
| Load balancer | `dualstack.eduall-alb-1225678267.ap-southeast-3.elb.amazonaws.com.` (pilih dari daftar yang muncul, kolom diisi otomatis) |
| Routing policy | Simple routing |
| Evaluate target health | Yes |

Catatan:
- Target alias sama dengan domain staging lain. Kalau ragu, buka record staging yang sudah berjalan dan samakan semua kolomnya
- Alias record tidak punya kolom TTL. Waktu penyebaran DNS mengikuti AWS
- Awalan `dualstack.` pada nama load balancer berarti load balancer mendukung IPv4 dan IPv6. Kalau record staging lain juga punya record `AAAA` dengan target yang sama, buat `AAAA` untuk domain baru dengan pengaturan yang sama
- Tidak perlu mengubah security group atau aturan load balancer kalau semua host sudah diteruskan ke target group yang sama
- Record tidak punya efek pada situs lain. Rollback cukup dengan menghapus record ini

#### Masalah yang sudah pernah muncul

| Gejala | Penyebab | Solusi |
|---|---|---|
| `curl` ke domain berhasil (`200`), tetapi browser biasa gagal, sedangkan incognito berhasil | State browser: cache DNS atau koneksi lama (domain pernah dibuka sebelum record dibuat), ekstensi, atau Secure DNS | `chrome://net-internals/#dns` (Clear host cache) dan `#sockets` (Flush socket pools), `resolvectl flush-caches`, hapus data situs untuk `edu-all.com`, nonaktifkan ekstensi, cek Secure DNS. Tidak ada yang perlu diubah di server |
| `dig: command not found` | `dig` tidak terpasang di mesin | Pakai `getent hosts <domain>` atau `curl`. `dig` ada di paket `dnsutils` atau `bind-utils` |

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
- [ ] Database production siap (RDS): database `prod_academy` dengan user `prod_academy` sendiri, dibuat seperti di 3.1 (host user, hak akses terbatas, `admin` hanya untuk membuat). Jangan berbagi database atau user dengan staging. Security group mengizinkan koneksi dari server ini, dan login dari server sudah diuji
- [ ] Image PHP production sama dengan staging (`php:8.4-fpm-alpine`, hasil salinan `Dockerfile` staging). Versi 8.3 tidak bisa memasang `composer.lock` aplikasi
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
  git clone git@github.com:Edu-ALL/eduall-academy.git eduall-academy/src
  ```

  Pastikan yang di-checkout adalah branch atau tag rilis production, bukan branch staging.

- [ ] Siapkan `.env` production dan dependensi **setelah** container berjalan (4.4), dengan langkah yang sama seperti di 3.2 (`composer install --no-dev --optimize-autoloader`, `key:generate`, `optimize`, `chown`). `DB_*` memakai `prod_academy`, `APP_ENV=production`, `APP_DEBUG=false`, dan `ODOO_DRIVER=http`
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
- [ ] Buat record `academy.edu-all.com` dengan target yang sama seperti domain production lain, misalnya `edu-all.com`. Pengaturannya sama dengan staging (A, Alias ke Application Load Balancer, region Jakarta, Simple routing, Evaluate target health Yes), lihat tabel di 3.5. Pilih load balancer yang dipakai domain production, bukan yang otomatis terisi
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

### Tindak lanjut: akses repo dan token

- [ ] Hapus token pribadi yang dipakai sementara untuk `git push` dari server (GitHub, Settings, Developer settings, Personal access tokens)
- [ ] Sekitar 18 repo aplikasi di server masih memakai fine-grained token di URL remote (teks biasa di `.git/config`). Pindahkan bertahap ke SSH: uji dulu `git ls-remote git@github.com:Edu-ALL/<repo>.git HEAD`, baru `git -C <folder>/src remote set-url origin git@github.com:Edu-ALL/<repo>.git`
- [ ] Cek tanggal kedaluwarsa token yang masih dipakai. Jika habis, `git pull` di repo itu gagal tiba-tiba
- [ ] `eduall-staging/src` dan `assessment/src` tidak memakai token. Jika repo itu privat, cek `git -C <folder>/src fetch --dry-run`
- [ ] Ganti kunci SSH di akun `all-inedu` (Owner) dengan akun mesin khusus: anggota biasa di tim `server-readonly` (Read) atau deploy key per repo, supaya akses server tidak berstatus Owner
- [ ] `staging-crm/src` men-track `storage/original-crm/oauth-private.key` dan `oauth-public.key` di git. Kunci privat sebaiknya tidak ada di repo

### Tindak lanjut: aplikasi academy dan database

- [ ] Di repo aplikasi, ubah `"php": "^8.3"` menjadi `"php": "^8.4"` di `composer.json`, jalankan `composer update --lock`, lalu commit. Tujuannya agar versi minimum yang dideklarasikan sama dengan yang dibutuhkan `composer.lock`
- [ ] Hapus pemetaan port `9103:9000` pada `php_staging_academy` (dan `9013` pada production) di `docker-compose.yml`, karena nginx memakai jaringan internal dan FastCGI tidak punya autentikasi. Service lain memakai pola yang sama, jadi bereskan sekaligus
- [ ] `nodejs npm` di `eduall-academy-staging/Dockerfile` tidak terpakai karena `public/build` sudah di-commit. Boleh dihapus untuk memperkecil image
- [ ] Catat `stag_academy` dan `prod_academy` untuk backup dan pemantauan RDS
- [ ] Simpan salinan `.env` aplikasi di luar repo, supaya tidak perlu ditulis ulang kalau hilang atau rusak: `cp eduall-academy-staging/src/.env ~/backup-env-academy-staging && chmod 600 ~/backup-env-academy-staging` (dan hal yang sama untuk production). Jangan salin ke repo atau tempat yang bisa dibaca orang lain
- [ ] Baris `version:` di `docker-compose.yml` sudah usang (peringatan `the attribute version is obsolete`). Hapus kapan-kapan
