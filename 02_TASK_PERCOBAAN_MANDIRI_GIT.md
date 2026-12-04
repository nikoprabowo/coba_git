# Workbook Praktik Mandiri: Belajar Git & GitHub dari Nol (Step-by-Step)

> **Pendamping Materi:** Baca [01_TUTORIAL_LENGKAP_GIT_DAN_GITHUB.md](./01_TUTORIAL_LENGKAP_GIT_DAN_GITHUB.md) jika Anda lupa konsep atau arti suatu perintah.  
> **Repository Contoh Mentor:** `https://github.com/nikoprabowo/coba_git`  
> **Aturan Utama:** Ketik semua perintah secara manual (jangan copy-paste membabi buta) dan **selalu jalankan `git status`** setiap selesai melakukan perubahan agar Anda benar-benar paham apa yang terjadi di balik layar.

---

## Panduan Pengerjaan

1. Siapkan satu folder khusus latihan di komputer Anda, misalnya: `D:\latihan-git` (atau di folder Documents Anda).
2. Kerjakan misi secara **berurutan dari Misi 0 hingga Misi 7** karena beberapa misi saling melanjutkan hasil dari misi sebelumnya.
3. Centang kotak `[ ]` menjadi `[x]` setiap kali Anda menyelesaikan langkah dan lolos **Kriteria Verifikasi** di akhir tiap misi.
4. Jika menemui kendala atau error, catat pesan errornya, coba cari solusinya di Bab 14 tutorial utama, dan diskusikan dengan mentor jika masih mentok.

---

## Misi 0: Persiapan Lingkungan, Akun GitHub & Identitas Git

**Tujuan:** Memastikan Git terpasang, akun GitHub siap digunakan, dan identitas Git Anda terekam dengan benar.

### Langkah Kerja
- [ ] **Task 0.1 — Pastikan Anda punya akun GitHub sendiri**
  1. Buka `https://github.com` di browser.
  2. Jika belum punya akun, klik **Sign up** dan daftar menggunakan email aktif Anda sendiri.
  3. Catat **username GitHub** dan **email GitHub** Anda di catatan pribadi.
  *(Jangan gunakan akun mentor `nikoprabowo` untuk membuat repo pribadi Anda sendiri — gunakan akun Anda sendiri agar Anda terbiasa mengelola repo dari nol).*

- [ ] **Task 0.2 — Cek instalasi Git di Terminal / Git Bash**
  Buka **Git Bash** (atau Terminal di VS Code), lalu jalankan:
  ```bash
  git --version
  ```
  Pastikan muncul nomor versi Git (contoh: `git version 2.x.x`).

- [ ] **Task 0.3 — Atur Identitas & Pengaturan Dasar Git**
  Ganti `<NAMA_ANDA>` dan `<EMAIL_GITHUB_ANDA>` dengan data akun GitHub Anda:
  ```bash
  git config --global user.name "<NAMA_ANDA>"
  git config --global user.email "<EMAIL_GITHUB_ANDA>"
  git config --global init.defaultBranch main
  ```
  Jika menggunakan VS Code, atur juga sebagai editor default:
  ```bash
  git config --global core.editor "code --wait"
  ```

- [ ] **Task 0.4 — Verifikasi Konfigurasi**
  Jalankan:
  ```bash
  git config --list
  ```
  Pastikan baris `user.name`, `user.email`, dan `init.defaultbranch=main` muncul sesuai data Anda.

### Kriteria Lulus Misi 0
- `git --version` berjalan tanpa error.
- `user.name` dan `user.email` di `git config --list` sudah sesuai dengan akun GitHub Anda.

---

## Misi 1: Mulai dari 0 — Membuat Repository Lokal (`git init`) & Commit Pertama

**Tujuan:** Memahami cara kerja Working Directory, Staging Area (`git add`), Local Repository (`git commit`), dan `git diff`.

### Langkah Kerja
- [ ] **Task 1.1 — Buat folder proyek baru dan masuk ke dalamnya**
  ```bash
  mkdir latihan-git-mandiri
  cd latihan-git-mandiri
  pwd
  ```
  *(Pastikan output `pwd` berakhir di `.../latihan-git-mandiri`)*.

- [ ] **Task 1.2 — Inisialisasi Git**
  ```bash
  git init
  git status
  ```
  **Amati:** Apa pesan dari `git status`? Pastikan tertulis `On branch main` dan `No commits yet`.
  Jalankan `ls -la` untuk melihat adanya folder tersembunyi `.git`.

- [ ] **Task 1.3 — Buat 2 file pertama**
  Buat file `README.md` dan `catatan.txt`:
  ```bash
  echo "# Proyek Latihan Git Mandiri" > README.md
  echo "Catatan belajar Git hari ke-1." > catatan.txt
  git status
  ```
  **Amati:** Kedua file muncul di bagian `Untracked files` berwarna merah.

- [ ] **Task 1.4 — Staging dan Commit Pertama (Hanya 1 File Dulu)**
  Mari latih ketelitian: masukkan **hanya `README.md`** dulu ke Staging Area, bukan `catatan.txt`!
  ```bash
  git add README.md
  git status
  ```
  **Amati:** `README.md` sekarang berwarna hijau (`Changes to be committed`), sedangkan `catatan.txt` masih merah (`Untracked files`).
  Sekarang commit `README.md`:
  ```bash
  git commit -m "docs: tambah README awal proyek"
  git status
  ```

- [ ] **Task 1.5 — Commit Kedua untuk `catatan.txt`**
  ```bash
  git add catatan.txt
  git commit -m "docs: tambah catatan belajar hari ke-1"
  ```

- [ ] **Task 1.6 — Ubah File & Amati `git diff`**
  Tambahkan satu baris baru ke `catatan.txt`:
  ```bash
  echo "Hari ini belajar init, add, commit, dan diff." >> catatan.txt
  git status
  git diff
  ```
  **Amati:** Baris baru muncul dengan awalan tanda **`+`** berwarna hijau.
  Sekarang simpan perubahan tersebut ke commit ketiga:
  ```bash
  git add catatan.txt
  git commit -m "docs: perbarui isi catatan belajar"
  ```

- [ ] **Task 1.7 — Cek Riwayat Commit**
  ```bash
  git log --oneline
  ```
  Pastikan terlihat **3 buah commit** yang rapi.

### Kriteria Lulus Misi 1
- `git status` menampilkan `nothing to commit, working tree clean`.
- `git log --oneline` menampilkan minimal 3 commit dengan pesan yang jelas.

---

## Misi 2: Membuat Repository di GitHub & Push Pertama

**Tujuan:** Menghubungkan repository lokal ke GitHub dari nol dan mengunggah seluruh commit Anda.

### Langkah Kerja
- [ ] **Task 2.1 — Buat Repository Kosong di Website GitHub**
  1. Login ke `https://github.com` dengan akun Anda.
  2. Klik ikon **`+`** di kanan atas -> **New repository**.
  3. Isi **Repository name**: `latihan-git-mandiri`.
  4. Isi **Description** (opsional): `Repository praktik mandiri belajar Git dan GitHub`.
  5. Pilih **Public**.
  6. **PENTING:** Jangan centang *Add a README file*, biarkan *Add .gitignore* = `None`, dan *Choose a license* = `None`.
  7. Klik **Create repository**.
  8. Salin URL HTTPS repository yang muncul (contoh: `https://github.com/<USERNAME_ANDA>/latihan-git-mandiri.git`).

- [ ] **Task 2.2 — Hubungkan Repo Lokal ke Remote `origin`**
  Pastikan terminal Anda masih di dalam folder `latihan-git-mandiri`, lalu jalankan:
  ```bash
  git branch -M main
  git remote add origin https://github.com/<USERNAME_ANDA>/latihan-git-mandiri.git
  git remote -v
  ```
  **Amati:** Harus muncul 2 baris (`fetch` dan `push`) yang menunjuk ke URL repo GitHub Anda.

- [ ] **Task 2.3 — Push ke GitHub**
  ```bash
  git push -u origin main
  ```
  > **Jika diminta login/autentikasi:**  
  > - Jika muncul pop-up **Git Credential Manager**: pilih **Sign in with your browser** dan izinkan akses.  
  > - Jika terminal meminta Username & Password secara teks: masukkan username GitHub Anda, lalu untuk password masukkan **Personal Access Token (PAT)** (bukan password akun web!).

- [ ] **Task 2.4 — Verifikasi di Browser**
  Refresh halaman repository `latihan-git-mandiri` di GitHub.
  Pastikan file `README.md`, `catatan.txt`, dan **3 commits** sudah tampil online.

### Kriteria Lulus Misi 2
- Isi `README.md` dan `catatan.txt` tampil di halaman GitHub Anda.
- Jumlah commit di GitHub sama dengan `git log --oneline` di lokal (3 commit).

---

## Misi 3: Mengamankan File Rahasia dengan `.gitignore`

**Tujuan:** Memastikan file sensitif (password/token/env) dan file sampah/log tidak pernah ikut ter-commit ke GitHub.

### Langkah Kerja
- [ ] **Task 3.1 — Buat File Dummy Rahasia & Folder Log**
  ```bash
  echo "API_KEY=rahasia_jangan_disebar_12345" > .env
  echo "SECRET=123" > rahasia.env
  mkdir logs
  echo "2026-01-01 INFO aplikasi jalan" > logs/app.log
  git status
  ```
  **Amati:** Ketiga file tersebut (` .env`, `rahasia.env`, `logs/`) muncul di `Untracked files`. **JANGAN di-`git add` dulu!**

- [ ] **Task 3.2 — Buat File `.gitignore`**
  Buat file bernama `.gitignore` di folder `latihan-git-mandiri`:
  ```bash
  echo "# File rahasia environment" > .gitignore
  echo ".env" >> .gitignore
  echo "*.env" >> .gitignore
  echo "" >> .gitignore
  echo "# Folder log" >> .gitignore
  echo "logs/" >> .gitignore
  ```

- [ ] **Task 3.3 — Uji Efek `.gitignore`**
  Jalankan:
  ```bash
  git status
  ```
  **Amati:** Perhatikan bahwa `.env`, `rahasia.env`, dan `logs/` **HILANG** dari daftar `Untracked files`! Satu-satunya file baru yang terdeteksi hanyalah `.gitignore`.

- [ ] **Task 3.4 — Commit & Push `.gitignore`**
  ```bash
  git add .gitignore
  git commit -m "chore: tambah aturan .gitignore untuk env dan logs"
  git push
  ```
  Cek di GitHub browser: pastikan hanya `.gitignore` yang ter-upload, sementara `.env` dan `logs/` **tetap ada di komputer Anda** namun **tidak ada di GitHub**.

### Kriteria Lulus Misi 3
- File `.env`, `rahasia.env`, dan `logs/app.log` masih ada di komputer lokal (`ls -la`).
- `git status` bersih (`working tree clean`).
- Di GitHub hanya muncul `.gitignore`, tidak ada file `.env` atau `logs/`.

---

## Misi 4: Sinkronisasi (`fetch` & `pull`) serta Praktik `git clone`

**Tujuan:** Memahami apa yang terjadi ketika perubahan dibuat di GitHub (atau oleh rekan tim) dan cara mengambil repository yang sudah ada dengan `git clone`.

### Langkah Kerja
- [ ] **Task 4.1 — Simulasi Perubahan dari Sisi Remote (Edit Langsung di Web GitHub)**
  1. Buka repo `latihan-git-mandiri` Anda di browser.
  2. Klik file `README.md`, lalu klik ikon **pensil (Edit this file)**.
  3. Tambahkan baris baru di bagian bawah: `Baris ini ditambahkan langsung dari website GitHub.`
  4. Klik **Commit changes...**, tulis pesan `"docs: update README dari web GitHub"`, lalu klik **Commit changes**.

- [ ] **Task 4.2 — Intip Perubahan dengan `git fetch` Sebelum `git pull`**
  Kembali ke terminal lokal di folder `latihan-git-mandiri`:
  ```bash
  # Ambil informasi terbaru dari GitHub tanpa mengubah file lokal
  git fetch origin

  # Bandingkan commit lokal Anda dengan origin/main di GitHub
  git log HEAD..origin/main --oneline
  ```
  **Amati:** Anda bisa melihat ada 1 commit baru di `origin/main` yang belum ada di komputer lokal!
  Sekarang gabungkan update tersebut ke lokal dengan `git pull`:
  ```bash
  git pull origin main
  cat README.md
  ```
  Pastikan baris baru dari web GitHub kini muncul di file `README.md` komputer Anda.

- [ ] **Task 4.3 — Praktik `git clone` Repository Contoh Mentor**
  Sekarang keluar dulu dari folder `latihan-git-mandiri` (ke folder induk) dan coba clone repository contoh milik mentor (`https://github.com/nikoprabowo/coba_git`):
  ```bash
  cd ..
  git clone https://github.com/nikoprabowo/coba_git.git contoh-mentor-coba-git
  cd contoh-mentor-coba-git
  ls -la
  git remote -v
  git log --oneline
  ```
  **Amati:** Tanpa menjalankan `git init` atau `git remote add`, folder hasil clone sudah otomatis terhubung ke `origin` (`https://github.com/nikoprabowo/coba_git.git`) dan memiliki seluruh riwayat commitnya.
  Setelah selesai melihat-lihat, kembali lagi ke folder proyek latihan Anda:
  ```bash
  cd ../latihan-git-mandiri
  ```

### Kriteria Lulus Misi 4
- `README.md` di folder `latihan-git-mandiri` sudah berisi kalimat yang Anda edit di web GitHub.
- Anda berhasil menjalankan `git clone` ke folder terpisah dan mengecek `git remote -v` di dalamnya.

---

## Misi 5: Branching & Pull Request (Alur Kerja Tim Profesional)

**Tujuan:** Terbiasa bekerja di branch terpisah, mengirim branch ke GitHub, membuat Pull Request (PR), dan melakukan merge via GitHub.

### Langkah Kerja
- [ ] **Task 5.1 — Buat Branch Baru `fitur-profil`**
  Pastikan Anda berada di branch `main` dan kondisinya bersih (`git status`):
  ```bash
  git switch main
  git switch -c fitur-profil
  git branch
  ```
  **Amati:** Tanda bintang `*` sekarang berada di `fitur-profil`.

- [ ] **Task 5.2 — Kerjakan Perubahan di Branch `fitur-profil`**
  Buat file `profil.md`:
  ```bash
  echo "# Profil Peserta" > profil.md
  echo "- Nama: <NAMA_ANDA>" >> profil.md
  echo "- Target: Menguasai alur kerja Git & GitHub" >> profil.md
  git add profil.md
  git commit -m "feat: tambah halaman profil peserta"
  ```

- [ ] **Task 5.3 — Buktikan `main` Tetap Aman & Terisolasi**
  Coba pindah sebentar ke `main` dan cek isi folder:
  ```bash
  git switch main
  ls -la
  ```
  **Amati:** File `profil.md` **TIDAK ADA** di `main`! Sekarang kembali lagi ke `fitur-profil`:
  ```bash
  git switch fitur-profil
  ls -la
  ```
  File `profil.md` muncul kembali! Ini membuktikan branch mengisolasi pekerjaan dengan aman.

- [ ] **Task 5.4 — Push Branch `fitur-profil` ke GitHub**
  ```bash
  git push -u origin fitur-profil
  ```

- [ ] **Task 5.5 — Buat & Merge Pull Request (PR) di GitHub**
  1. Buka repo `latihan-git-mandiri` di browser.
  2. Klik tombol hijau **Compare & pull request** untuk `fitur-profil`.
  3. Pastikan bagian atas menunjukkan: `base: main` <- `compare: fitur-profil`.
  4. Isi deskripsi PR dengan jelas (misal: *"Menambahkan file profil.md sebagai latihan workflow Pull Request"*).
  5. Klik **Create pull request**.
  6. Buka tab **Files changed** di PR tersebut untuk membiasakan diri melakukan *code review* diri sendiri.
  7. Kembali ke tab **Conversation**, klik **Merge pull request** -> **Confirm merge**.
  8. Setelah muncul status ungu **Merged**, klik tombol **Delete branch** di GitHub.

- [ ] **Task 5.6 — Sinkronkan Lokal Setelah PR di-Merge**
  ```bash
  git switch main
  git pull origin main
  git branch -d fitur-profil
  git log --oneline --graph --all
  ```

### Kriteria Lulus Misi 5
- File `profil.md` sekarang sudah ada di branch `main` lokal maupun GitHub.
- Branch `fitur-profil` lokal dan remote sudah bersih terhapus.
- Di GitHub tab **Pull requests** -> **Closed**, tercatat 1 PR berstatus *Merged*.

---

## Misi 6: Simulasi & Penyelesaian Merge Conflict (Wajib Bisa!)

**Tujuan:** Tidak panik saat menghadapi `CONFLICT`, memahami cara membaca marker conflict, dan menyelesaikannya dengan benar.

### Langkah Kerja
- [ ] **Task 6.1 — Siapkan File Target Conflict di `main`**
  Pastikan Anda di `main`:
  ```bash
  git switch main
  echo "Status jadwal: Belum ditentukan" > jadwal.txt
  git add jadwal.txt
  git commit -m "docs: tambah file jadwal awal"
  ```

- [ ] **Task 6.2 — Buat Branch Pertama (`cabang-senin`) & Ubah `jadwal.txt`**
  ```bash
  git switch -c cabang-senin
  echo "Status jadwal: Pertemuan diadakan hari Senin jam 19.00" > jadwal.txt
  git add jadwal.txt
  git commit -m "docs: atur jadwal ke hari Senin"
  ```

- [ ] **Task 6.3 — Kembali ke `main`, Buat Branch Kedua (`cabang-rabu`) & Ubah Baris yang SAMA**
  ```bash
  git switch main
  git switch -c cabang-rabu
  echo "Status jadwal: Pertemuan diadakan hari Rabu jam 20.00" > jadwal.txt
  git add jadwal.txt
  git commit -m "docs: atur jadwal ke hari Rabu"
  ```

- [ ] **Task 6.4 — Merge `cabang-senin` ke `main` (Ini akan Sukses)**
  ```bash
  git switch main
  git merge cabang-senin
  ```
  Output akan berhasil (*Fast-forward*).

- [ ] **Task 6.5 — Merge `cabang-rabu` ke `main` (Ini akan Memicu CONFLICT!)**
  ```bash
  git merge cabang-rabu
  ```
  **Amati:** Akan muncul pesan:
  `CONFLICT (content): Merge conflict in jadwal.txt`
  `Automatic merge failed; fix conflicts and then commit the result.`

  Jalankan `git status` dan lihat isi `jadwal.txt`:
  ```bash
  git status
  cat jadwal.txt
  ```
  Isi `jadwal.txt` akan tampak seperti ini:
  ```text
  <<<<<<< HEAD
  Status jadwal: Pertemuan diadakan hari Senin jam 19.00
  =======
  Status jadwal: Pertemuan diadakan hari Rabu jam 20.00
  >>>>>>> cabang-rabu
  ```

- [ ] **Task 6.6 — Selesaikan Conflict Secara Manual**
  1. Buka `jadwal.txt` menggunakan Notepad / VS Code / editor pilihan Anda.
  2. Hapus **semua marker** (`<<<<<<< HEAD`, `=======`, `>>>>>>> cabang-rabu`) dan putuskan isi finalnya, misalnya menggabungkan keduanya:
     ```text
     Status jadwal: Pertemuan diadakan hari Senin 19.00 dan Rabu 20.00
     ```
  3. Simpan file `jadwal.txt`.
  4. Jalankan perintah penyelesaian merge:
     ```bash
     git add jadwal.txt
     git commit -m "merge: selesaikan conflict jadwal antara cabang-senin dan cabang-rabu"
     ```
  5. Bersihkan kedua branch latihan tersebut & push ke GitHub:
     ```bash
     git branch -d cabang-senin cabang-rabu
     git log --oneline --graph --all -n 8
     git push origin main
     ```

### Kriteria Lulus Misi 6
- `jadwal.txt` tidak lagi mengandung teks `<<<<<<<`, `=======`, atau `>>>>>>>`.
- `git status` bersih (`nothing to commit, working tree clean`).
- `git log --oneline --graph --all` menunjukkan cabang yang terpisah lalu menyatu kembali di merge commit.

---

## Misi 7: Penyelamatan Darurat (`restore`, `stash`, dan `revert`)

**Tujuan:** Mampu membatalkan perubahan salah tanpa merusak riwayat proyek dan menyimpan kerjaan sementara saat harus berpindah branch.

### Langkah Kerja
- [ ] **Task 7.1 — Membatalkan Editan Lokal dengan `git restore`**
  1. Rusak/edit file `README.md` secara sengaja:
     ```bash
     echo "TEKS SALAH YANG TIDAK JADI DIPAKAI" >> README.md
     git diff README.md
     ```
  2. Batalkan perubahan tersebut sebelum di-commit:
     ```bash
     git restore README.md
     git status
     ```
  **Amati:** Teks salah hilang dan `README.md` kembali persis seperti commit terakhir.

- [ ] **Task 7.2 — Menyimpan Kerjaan Setengah Jadi dengan `git stash`**
  1. Buat branch sementara `eksperimen`:
     ```bash
     git switch -c eksperimen
     echo "Catatan tambahan di tengah jalan" >> catatan.txt
     git status
     ```
  2. Bayangkan Anda mendadak harus cek branch `main` tanpa ingin men-commit perubahan setengah jadi di `catatan.txt`:
     ```bash
     git stash push -m "wip: catatan belum selesai"
     git status
     ```
     **Amati:** `working tree clean`! Perubahan disimpan aman di dalam stash.
  3. Cek `main` sebentar, lalu kembali ke `eksperimen` dan keluarkan stash:
     ```bash
     git switch main
     git switch eksperimen
     git stash list
     git stash pop
     git status
     ```
     **Amati:** Perubahan pada `catatan.txt` kembali muncul di folder kerja! (Sekarang commit atau `git restore catatan.txt` lalu kembali ke `main` dan hapus branch `eksperimen` dengan `git branch -D eksperimen`).

- [ ] **Task 7.3 — Membatalkan Commit yang Sudah Terlanjur Di-Push dengan `git revert`**
  1. Pastikan Anda di branch `main`. Buat satu file "kesalahan", commit, lalu push ke GitHub:
     ```bash
     git switch main
     echo "Ini file yang salah upload" > file_salah.txt
     git add file_salah.txt
     git commit -m "oops: tidak sengaja tambah file_salah"
     git push
     ```
  2. Lihat hash commit terakhir tersebut:
     ```bash
     git log -n 3 --oneline
     ```
  3. Batalkan commit tersebut secara **aman** dengan `git revert` (ganti `<HASH_COMMIT_OOPS>` dengan kode 7 karakter di depan pesan `oops:...`):
     ```bash
     git revert --no-edit <HASH_COMMIT_OOPS>
     git push
     ```
  4. Cek folder lokal dan GitHub: `file_salah.txt` sudah terhapus secara resmi lewat sebuah commit baru `Revert "oops: tidak sengaja tambah file_salah"`, tanpa merusak riwayat Git!

### Kriteria Lulus Misi 7
- `git stash list` kosong (sudah di-`pop` dan dibersihkan).
- `file_salah.txt` tidak ada lagi di `main`, dan di `git log --oneline` tercatat commit `Revert ...`.

---

## Misi Bonus (Tantangan Kolaborasi): Fork & Pull Request ke Repo Mentor

**Tujuan:** Mempraktikkan kontribusi nyata ke repository orang lain (`https://github.com/nikoprabowo/coba_git`) menggunakan alur **Fork & Pull Request**.

*(Kerjakan misi ini jika mentor sudah mengisi repo `https://github.com/nikoprabowo/coba_git` dan mengizinkan Anda mengirim PR perkenalan).*

### Langkah Kerja
- [ ] **Bonus 1:** Buka `https://github.com/nikoprabowo/coba_git` -> klik **Fork** di kanan atas -> klik **Create fork**.
- [ ] **Bonus 2:** Clone repository **hasil Fork milik Anda sendiri** ke folder baru di komputer (di luar folder `latihan-git-mandiri`):
  ```bash
  cd ..
  git clone https://github.com/<USERNAME_ANDA>/coba_git.git kolaborasi-coba-git
  cd kolaborasi-coba-git
  ```
- [ ] **Bonus 3:** Daftarkan repo asli mentor sebagai `upstream`:
  ```bash
  git remote add upstream https://github.com/nikoprabowo/coba_git.git
  git remote -v
  ```
- [ ] **Bonus 4:** Buat branch baru khusus tugas Anda (misal `peserta-<nama_anda>`):
  ```bash
  git switch -c peserta-<nama_anda>
  ```
- [ ] **Bonus 5:** Buat folder/file perkenalan Anda, misal `peserta/<nama_anda>.md` berisi nama, tanggal belajar, dan kesan belajar Git.
- [ ] **Bonus 6:** `git add`, `git commit`, lalu push ke **Fork Anda** (`origin`):
  ```bash
  git push -u origin peserta-<nama_anda>
  ```
- [ ] **Bonus 7:** Buka GitHub, klik **Compare & pull request** dari branch `peserta-<nama_anda>` di Fork Anda menuju branch `main` milik `nikoprabowo/coba_git`, lalu kirim Pull Request dan beri tahu mentor untuk me-review PR Anda!

---

## Lembar Evaluasi & Pertanyaan Pemahaman Mandiri

Sebelum dinyatakan lulus praktik mandiri, pastikan Anda bisa menjawab pertanyaan berikut **tanpa melihat contekan**:

| No | Pertanyaan Evaluasi | Sudah Paham? |
| :-: | :--- | :-: |
| 1 | Apa perbedaan antara **Git** dan **GitHub**? | `[ ]` |
| 2 | Apa bedanya **`git init`** dan **`git clone`**? Kapan masing-masing dipakai? | `[ ]` |
| 3 | Jelaskan perjalanan file dari diedit sampai masuk ke GitHub (`Working Dir` -> `add` -> `commit` -> `push`)! | `[ ]` |
| 4 | Mengapa kita wajib membuat **`.gitignore`** sejak awal proyek? | `[ ]` |
| 5 | Apa bedanya **`git fetch`** dan **`git pull`**? | `[ ]` |
| 6 | Mengapa di tim kita bekerja di **branch baru + Pull Request**, bukan langsung commit ke `main`? | `[ ]` |
| 7 | Apa arti penanda `<<<<<<<`, `=======`, dan `>>>>>>>` saat terjadi **Merge Conflict**? | `[ ]` |
| 8 | Kapan harus memakai **`git revert`** dibanding **`git reset --hard`**? | `[ ]` |
| 9 | Mengapa terminal menolak password akun web GitHub saat `git push`, dan apa penggantinya? | `[ ]` |

### Bukti Penyelesaian (Untuk Dicek Mentor)
- **Link Repository Mandiri Anda:** `https://github.com/<USERNAME_ANDA>/latihan-git-mandiri`
- **Jumlah Total Commit di `main`:** `___` commit (minimal 8+ commit)
- **Link Pull Request yang sudah di-Merge (Misi 5):** `...`
- **Link Pull Request Bonus ke `nikoprabowo/coba_git` (jika dikerjakan):** `...`
