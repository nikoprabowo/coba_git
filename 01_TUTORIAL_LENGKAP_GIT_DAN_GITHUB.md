# Panduan Lengkap Belajar Git & GitHub dari Nol sampai Siap Kolaborasi

> **Studi Kasus Repository:** `https://github.com/nikoprabowo/coba_git`  
> **Target Pembaca:** Pemula yang ingin memahami Git dan GitHub secara menyeluruh — mulai dari konsep paling dasar, alur kerja harian, branching, menangani merge conflict, kolaborasi tim dengan Pull Request, hingga penyelamatan kesalahan.

---

## Daftar Isi

1. [Pendahuluan & Konsep Dasar](#1-pendahuluan--konsep-dasar)
2. [Persiapan & Instalasi Git](#2-persiapan--instalasi-git)
3. [Konfigurasi Awal & Autentikasi GitHub](#3-konfigurasi-awal--autentikasi-github)
4. [Studi Kasus 1: Memulai Project dari Nol (`git init` ke GitHub)](#4-studi-kasus-1-memulai-project-dari-nol-git-init-ke-github)
5. [Studi Kasus 2: Mengambil Repository dari GitHub (`git clone`)](#5-studi-kasus-2-mengambil-repository-dari-github-git-clone)
6. [Siklus Kerja Harian & Pemeriksaan Perubahan](#6-siklus-kerja-harian--pemeriksaan-perubahan)
7. [Mengabaikan File dengan `.gitignore`](#7-mengabaikan-file-dengan-gitignore)
8. [Melihat Riwayat Commit (`git log` & `git show`)](#8-melihat-riwayat-commit-git-log--git-show)
9. [Branching & Merging (Bekerja Paralel dengan Aman)](#9-branching--merging-bekerja-paralel-dengan-aman)
10. [Memahami & Menyelesaikan Merge Conflict](#10-memahami--menyelesaikan-merge-conflict)
11. [Sinkronisasi Remote & Kolaborasi Tim (Pull Request & Fork)](#11-sinkronisasi-remote--kolaborasi-tim-pull-request--fork)
12. [Membatalkan Kesalahan & Penyelamatan (`restore`, `amend`, `revert`, `reset`, `stash`)](#12-membatalkan-kesalahan--penyelamatan-restore-amend-revert-reset-stash)
13. [Tagging & Rilis Versi (`git tag`)](#13-tagging--rilis-versi-git-tag)
14. [Cheat Sheet & Troubleshooting Masalah Umum](#14-cheat-sheet--troubleshooting-masalah-umum)

---

## 1. Pendahuluan & Konsep Dasar

### 1.1 Apa itu Git?
**Git** adalah sistem pengontrol versi terdistribusi (*Distributed Version Control System* / DVCS). Bayangkan Git seperti **"mesin waktu"** dan **"buku catatan super"** untuk folder proyek Anda:
- Setiap kali Anda mencapai titik kerja yang penting, Anda bisa menyimpan *snapshot* (foto kondisi seluruh file saat itu) yang disebut **Commit**.
- Anda bisa melihat **siapa** yang mengubah baris kode tertentu, **kapan** diubah, dan **mengapa** diubah.
- Jika kode baru ternyata rusak, Anda bisa kembali (*rollback*) ke versi sebelumnya yang masih berjalan normal.
- Banyak orang bisa mengerjakan fitur yang berbeda di proyek yang sama secara bersamaan tanpa saling menimpa file.

### 1.2 Apa Bedanya Git dan GitHub?
Banyak pemula mengira Git dan GitHub adalah hal yang sama. Keduanya berbeda namun saling melengkapi:

| Aspek | Git | GitHub |
| :--- | :--- | :--- |
| **Jenis** | Software / tool CLI yang diinstal di komputer Anda | Layanan web / *cloud hosting* untuk menyimpan repository Git |
| **Lokasi** | Berjalan **lokal** di komputer/laptop | Berjalan di **internet (cloud)** |
| **Koneksi Internet** | Tidak wajib (commit, branch, log bisa offline) | Wajib (untuk `push`, `pull`, `clone`, Pull Request) |
| **Fungsi Utama** | Mencatat riwayat perubahan file & mengelola branch | Backup online, kolaborasi tim, Pull Request, Code Review, Issues |
| **Alternatif** | (Tidak ada padanan persis sepopuler Git) | GitLab, Bitbucket, Gitea |

### 1.3 Empat Area Kerja dalam Git (Wajib Paham!)
Agar tidak pernah bingung dengan perintah Git, pahami diagram alur berikut:

```text
+-------------------+     git add      +------------------+    git commit    +--------------------+
| Working Directory | ---------------> |   Staging Area   | ---------------> |  Local Repository  |
|  (Folder Kerja)   |                  | (Daftar Tunggu)  |                  |   (Folder .git)    |
+-------------------+                  +------------------+                  +--------------------+
         ^                                                                            |     ^
         |                                                                   git push |     | git pull /
         |                             git checkout / restore                         v     | git fetch
         +------------------------------------------------------------------- [ GitHub (Remote) ]
                                                                               coba_git (origin)
```

Penjelasan masing-masing area:
1. **Working Directory (Folder Kerja):** Folder biasa tempat Anda membuat, mengedit, atau menghapus file (misalnya `D:\project\coba_git`).
2. **Staging Area (Index):** "Keranjang belanja" sementara. Di sini Anda memilih file mana saja yang siap dimasukkan ke dalam snapshot/commit berikutnya.
3. **Local Repository (`.git`):** Folder tersembunyi bernama `.git` di dalam proyek Anda yang menyimpan seluruh riwayat commit, branch, dan konfigurasi lokal.
4. **Remote Repository:** Salinan repository yang berada di server internet (contoh: `https://github.com/nikoprabowo/coba_git`). Nama default remote di Git biasanya **`origin`**.

### 1.4 Empat Status File di Git
Setiap file di dalam folder proyek Git selalu berada dalam salah satu status berikut:
- **Untracked:** File baru yang belum pernah dikenal/dicatat oleh Git sama sekali.
- **Unmodified (Clean):** File sudah tercatat di Git dan belum ada perubahan sejak commit terakhir.
- **Modified:** File sudah tercatat di Git dan baru saja Anda ubah isinya, namun belum dimasukkan ke Staging Area.
- **Staged:** Perubahan file sudah ditandai dengan `git add` dan siap untuk di-commit.

```text
  [Untracked] --- (git add) ---> [Staged] --- (git commit) ---> [Unmodified]
                                    ^                                |
                                    |                                | (edit file)
                                (git add)                            v
                                    +--------------------------- [Modified]
```

---

## 2. Persiapan & Instalasi Git

### 2.1 Instalasi Git di Windows
1. Buka situs resmi: `https://git-scm.com/download/win`
2. Unduh installer **64-bit Git for Windows Setup**.
3. Jalankan installer. Anda bisa menekan **Next** pada sebagian besar langkah, tetapi perhatikan beberapa opsi penting berikut:
   - **Choosing the default editor used by Git:** Pilih **Visual Studio Code** (jika sudah terinstal) atau **Nano** (lebih mudah daripada Vim untuk pemula).
   - **Adjusting the name of the initial branch in new repositories:** Pilih **Override the default branch name for new repositories** dan isi **`main`**.
   - **Adjusting your PATH environment:** Pilih **Git from the command line and also from 3rd-party software** (rekomendasi).
   - **Configuring the terminal emulator:** Pilih **Use MinTTY** (default untuk Git Bash).
   - **Choose a credential helper:** Pastikan **Git Credential Manager** tercentang! Ini sangat membantu saat login ke GitHub.

### 2.2 Instalasi di macOS / Linux (Opsional)
- **macOS:** Buka Terminal, jalankan `xcode-select --install` atau `brew install git`.
- **Ubuntu/Debian:** Jalankan `sudo apt update && sudo apt install git -y`.

### 2.3 Verifikasi Instalasi
Buka **Git Bash** (atau PowerShell / Terminal di VS Code), lalu ketik:

```bash
git --version
```

Jika muncul output seperti `git version 2.47.0` (atau versi lain), artinya Git sudah berhasil terinstal.

### 2.4 Perintah Navigasi Terminal Dasar (Yang Sering Dipakai)
Saat menggunakan Git Bash atau Terminal, Anda akan sering berpindah folder:

| Perintah | Fungsi | Contoh |
| :--- | :--- | :--- |
| `pwd` | Melihat lokasi folder saat ini | `pwd` |
| `ls -la` | Melihat seluruh isi folder (termasuk file tersembunyi seperti `.git`) | `ls -la` |
| `cd <folder>` | Masuk ke dalam folder | `cd coba_git` |
| `cd ..` | Keluar 1 tingkat ke folder induk | `cd ..` |
| `mkdir <nama>` | Membuat folder baru | `mkdir latihan-git` |
| `touch <file>` | Membuat file kosong (di Git Bash / macOS / Linux) | `touch catatan.txt` |
| `clear` | Membersihkan layar terminal | `clear` |

---

## 3. Konfigurasi Awal & Autentikasi GitHub

### 3.1 Mengatur Identitas Git (Wajib Dilakukan Sekali)
Setiap commit di Git harus memiliki nama dan email pembuatnya. GitHub memakai **email** tersebut untuk menghubungkan commit Anda dengan profil GitHub Anda.

Contoh konfigurasi dengan identitas pemilik repository contoh (`nikoprabowo`):

```bash
git config --global user.name "nikoprabowo"
git config --global user.email "nikoberwibowo@gmail.com"
```

> **Catatan Penting untuk Peserta/Teman:**  
> Saat Anda belajar mandiri menggunakan akun GitHub Anda sendiri, **ganti** `user.name` dan `user.email` di atas dengan username dan email yang terdaftar di akun GitHub **Anda sendiri**! Contoh:
> ```bash
> git config --global user.name "nama-github-anda"
> git config --global user.email "email-github-anda@gmail.com"
> ```

Pengaturan tambahan yang sangat disarankan:

```bash
# Menjadikan 'main' sebagai nama branch utama default saat git init
git config --global init.defaultBranch main

# Mengatur VS Code sebagai editor default Git (jika pakai VS Code)
git config --global core.editor "code --wait"

# Melihat semua konfigurasi Git yang aktif saat ini
git config --list
```

> **Tip Lokal vs Global:**
> - `--global` berlaku untuk **semua** proyek di komputer Anda.
> - `--local` (dijalankan di dalam folder proyek tertentu) hanya berlaku untuk proyek itu saja — berguna jika Anda punya akun kerja dan akun pribadi di komputer yang sama.

### 3.2 Cara Autentikasi ke GitHub (PENTING!)
Saat Anda melakukan `git push` atau `git clone` repository private, GitHub perlu memverifikasi identitas Anda.

> **PERINGATAN PENTING TENTANG PASSWORD GITHUB:**  
> Sejak **13 Agustus 2021**, GitHub **TIDAK LAGI MENERIMA password akun GitHub** untuk perintah `git` di terminal (HTTPS).  
> Password akun GitHub hanya digunakan untuk **login di website `github.com`**. Jika Anda memasukkan password akun saat terminal meminta password untuk `git push`, GitHub akan menolak dengan error `Support for password authentication was removed`.  
> **Jangan pernah** menyimpan atau menuliskan password akun Anda ke dalam file kode atau repository Git!

Ada **3 cara resmi** untuk autentikasi Git ke GitHub:

#### Metode A: Git Credential Manager / Login via Browser (Paling Mudah untuk Pemula Windows)
Saat pertama kali melakukan `git push` dengan URL HTTPS (`https://github.com/nikoprabowo/coba_git.git`):
1. Akan muncul jendela pop-up **GitHub Sign In** (Git Credential Manager).
2. Klik **Sign in with your browser**.
3. Browser akan terbuka ke `github.com`. Jika belum login, login menggunakan username/email (`nikoprabowo` / `nikoberwibowo@gmail.com`) dan password Anda di browser tersebut.
4. Klik **Authorize git-ecosystem**.
5. Selesai! Windows akan menyimpan token sesi tersebut secara aman di *Windows Credential Manager*, jadi Anda tidak perlu login ulang di setiap perintah.

#### Metode B: Personal Access Token (PAT)
Jika jendela browser tidak muncul dan terminal meminta Username & Password secara manual:
1. Login ke `https://github.com` lewat browser.
2. Klik foto profil di pojok kanan atas -> **Settings**.
3. Scroll ke paling bawah di sidebar kiri -> klik **Developer settings**.
4. Pilih **Personal access tokens** -> **Tokens (classic)** -> **Generate new token (classic)**.
5. Beri nama catatan (misal: `Laptop Windows`), pilih masa berlaku (*Expiration*), dan centang scope **`repo`**.
6. Klik **Generate token** lalu **salin tokennya** (biasanya diawali `ghp_...`). Simpan di tempat aman karena hanya tampil sekali!
7. Saat terminal meminta:
   - `Username for 'https://github.com':` masukkan **`nikoprabowo`** (atau username Anda)
   - `Password for 'https://...':` tempel (**paste**) **Token (`ghp_...`)** tadi, BUKAN password login web! (Catatan: di terminal password tidak memunculkan karakter/bintang saat diketik/paste, cukup tekan Enter).

#### Metode C: SSH Key (Direkomendasikan untuk Penggunaan Jangka Panjang)
Dengan SSH, Anda tidak perlu mengetik username/token lagi saat push/pull, dan URL remote berbentuk `git@github.com:nikoprabowo/coba_git.git`.
Langkah singkatnya:
1. Buat SSH key di terminal:
   ```bash
   ssh-keygen -t ed25519 -C "nikoberwibowo@gmail.com"
   ```
   (Tekan Enter terus untuk menerima lokasi default).
2. Tampilkan public key Anda:
   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```
3. Salin seluruh baris output (`ssh-ed25519 AAAA...`).
4. Buka GitHub -> **Settings** -> **SSH and GPG keys** -> **New SSH key** -> tempel key tersebut -> **Add SSH key**.
5. Uji koneksi:
   ```bash
   ssh -T git@github.com
   ```
   Jika muncul `Hi nikoprabowo! You've successfully authenticated...`, berarti SSH sudah aktif.

---

## 4. Studi Kasus 1: Memulai Project dari Nol (`git init` ke GitHub)

Pada skenario ini, Anda sudah membuat folder proyek di komputer lokal dan ingin melacaknya dengan Git lalu mengunggahnya ke `https://github.com/nikoprabowo/coba_git`.

### Langkah 1: Buat Folder Proyek & Masuk ke Dalamnya
```bash
mkdir coba_git
cd coba_git
```

### Langkah 2: Inisialisasi Git (`git init`)
```bash
git init
```
Output yang diharapkan:
```text
Initialized empty Git repository in D:/.../coba_git/.git/
```
Perintah ini menciptakan folder tersembunyi `.git`. Mulai detik ini, folder `coba_git` adalah sebuah repository Git lokal.

> **Peringatan:** Jangan pernah menjalankan `git init` di folder `C:\Users\NamaAnda` atau Desktop, karena Git akan melacak seluruh isi laptop Anda! Selalu pastikan `pwd` berada di dalam folder proyek spesifik.

### Langkah 3: Buat File Pertama & Cek Status (`git status`)
Mari buat file `README.md`:
```bash
echo "# Coba Git" > README.md
echo "Repository latihan belajar Git dan GitHub." >> README.md
```
Sekarang cek status repository dengan perintah yang paling sering Anda pakai:
```bash
git status
```
Output:
```text
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include what will be committed)
        README.md

nothing added to commit but untracked files present (use "git add <file>..." to track)
```
Artinya: Anda berada di branch `main`, belum ada commit sama sekali, dan ada file baru `README.md` yang masih *Untracked* (berwarna merah).

### Langkah 4: Masukkan ke Staging Area (`git add`)
Untuk memilih file yang akan disimpan ke commit berikutnya:
```bash
# Menambahkan 1 file spesifik (lebih rapi dan terkontrol)
git add README.md

# ATAU menambahkan semua file baru/berubah di folder saat ini sekaligus
git add .
```
Cek kembali dengan `git status`:
```text
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   README.md
```
Sekarang `README.md` berwarna hijau di bawah `Changes to be committed` (artinya berada di Staging Area).

### Langkah 5: Simpan Snapshot (`git commit`)
```bash
git commit -m "docs: inisialisasi repository dan tambah README"
```
Output:
```text
[main (root-commit) a1b2c3d] docs: inisialisasi repository dan tambah README
 1 file changed, 2 insertions(+)
 create mode 100644 README.md
```
Selamat! Commit pertama Anda sudah tersimpan secara permanen di Local Repository dengan ID hash unik (misal `a1b2c3d`).

#### Tips Menulis Pesan Commit yang Baik (Best Practice)
Hindari pesan seperti `"update"`, `"benerin bug"`, `"asdf"`, atau `"revisi 2 final banget"`. Gunakan pola **Conventional Commits** yang singkat, jelas, dan menjelaskan *apa yang berubah*:
- `feat: tambah halaman login pengguna` (fitur baru)
- `fix: perbaiki error validasi email kosong` (perbaikan bug)
- `docs: lengkapi panduan instalasi di README` (dokumentasi)
- `refactor: rapikan fungsi hitung diskon` (perbaikan struktur kode tanpa ubah perilaku)
- `chore: tambah aturan .gitignore untuk file env` (tugas pemeliharaan/konfigurasi)

### Langkah 6: Buat Repository Kosong di GitHub
1. Login ke `https://github.com` menggunakan akun Anda (`nikoprabowo`).
2. Klik tanda **`+`** di pojok kanan atas -> **New repository**.
3. Isi **Repository name**: `coba_git`.
4. Pilih **Public** (bisa dilihat orang lain) atau **Private** (hanya Anda & kolaborator yang diundang).
5. **PENTING:** Karena Anda sudah punya commit di lokal, **JANGAN** mencentang *Add a README file*, *Add .gitignore*, atau *Choose a license* agar GitHub membuat repo yang benar-benar kosong.
6. Klik **Create repository**.
7. URL repository Anda akan menjadi: `https://github.com/nikoprabowo/coba_git.git`.

### Langkah 7: Hubungkan Lokal ke Remote GitHub & Push
Di terminal lokal (di dalam folder `coba_git`):

```bash
# 1. Pastikan nama branch utama adalah 'main'
git branch -M main

# 2. Daftarkan alamat GitHub dengan nama alias 'origin'
git remote add origin https://github.com/nikoprabowo/coba_git.git

# 3. Verifikasi alamat remote sudah benar
git remote -v
```
Output `git remote -v`:
```text
origin  https://github.com/nikoprabowo/coba_git.git (fetch)
origin  https://github.com/nikoprabowo/coba_git.git (push)
```

Sekarang kirim seluruh commit dari lokal ke GitHub:
```bash
git push -u origin main
```
- `origin` = nama remote tujuan.
- `main` = nama branch yang dikirim.
- `-u` (`--set-upstream`) = mengikat branch `main` lokal dengan `origin/main` di GitHub. Cukup dipakai **sekali saja** pada push pertama; untuk push berikutnya di branch ini Anda cukup mengetik **`git push`**.

Refresh halaman `https://github.com/nikoprabowo/coba_git` di browser — file `README.md` dan riwayat commit Anda kini sudah tampil online!

---

## 5. Studi Kasus 2: Mengambil Repository dari GitHub (`git clone`)

Jika repository sudah ada di GitHub (misalnya `https://github.com/nikoprabowo/coba_git` atau Anda berpindah ke komputer lain), Anda **tidak perlu** memakai `git init` lagi. Cukup gunakan **`git clone`**.

```bash
# Pindah dulu ke folder induk tempat Anda ingin menaruh proyek
cd D:\work\latihan

# Clone repository dari GitHub
git clone https://github.com/nikoprabowo/coba_git.git
```

Apa yang otomatis dilakukan oleh `git clone`?
1. Membuat folder baru bernama `coba_git`.
2. Mengunduh seluruh file **dan seluruh riwayat commit** (folder `.git`).
3. Otomatis mendaftarkan `origin` yang mengarah ke `https://github.com/nikoprabowo/coba_git.git`.
4. Otomatis *checkout* ke branch utama (`main`).

Jangan lupa masuk ke dalam foldernya setelah clone:
```bash
cd coba_git
```

> **Tip:** Jika ingin menamai folder lokal berbeda dari nama repo GitHub:
> ```bash
> git clone https://github.com/nikoprabowo/coba_git.git folder-latihan-saya
> ```

---

## 6. Siklus Kerja Harian & Pemeriksaan Perubahan

Setelah repository terhubung dengan GitHub, pekerjaan sehari-hari Anda akan berputar di siklus berikut:

```text
1. git pull                  (ambil update terbaru dari teman/GitHub sebelum kerja)
2. Edit / tambah / hapus file (bekerja seperti biasa)
3. git status                (cek file mana saja yang berubah)
4. git diff                  (cek baris demi baris apa yang diubah)
5. git add <file>            (masukkan ke staging area)
6. git commit -m "pesan"     (simpan snapshot di lokal)
7. git push                  (kirim ke GitHub)
```

### Memeriksa Perubahan Baris Kode dengan `git diff`
Sebelum commit, membiasakan diri mengecek `git diff` mencegah Anda tidak sengaja meng-commit kode debug, typo, atau password:

```bash
# Melihat perubahan yang BELUM di-stage (Working Directory vs Staging/Commit terakhir)
git diff

# Melihat perubahan yang SUDAH di-stage (Staging Area vs Commit terakhir)
git diff --staged

# Melihat ringkasan nama file & jumlah baris berubah saja
git diff --stat
```

Cara membaca output `git diff`:
- Baris diawali **`-`** (merah): baris yang dihapus atau versi lama.
- Baris diawali **`+`** (hijau): baris yang ditambahkan atau versi baru.

### Menghapus atau Memindahkan File yang Sudah Terlacak Git
```bash
# Menghapus file dari folder sekaligus menandai penghapusan di Git
git rm nama_file.txt
git commit -m "chore: hapus file lama"

# Mengganti nama atau memindahkan file
git mv nama_lama.txt folder_baru/nama_baru.txt
git commit -m "refactor: pindah lokasi file"
```

---

## 7. Mengabaikan File dengan `.gitignore`

Tidak semua file di dalam folder proyek boleh masuk ke Git/GitHub! Contoh file yang **harus diabaikan**:
- File rahasia / kredensial: `.env`, `secrets.json`, `*.pem`, `credentials.txt`.
- Folder dependency yang ukurannya raksasa dan bisa diinstal ulang: `node_modules/`, `venv/`, `.venv/`, `vendor/`.
- File hasil build/kompilasi: `dist/`, `build/`, `*.exe`, `*.pyc`, `__pycache__/`.
- File sampah sistem operasi & editor: `.DS_Store` (macOS), `Thumbs.db` (Windows), `.vscode/` (opsional).

### Cara Membuat `.gitignore`
Buat file bernama persis **`.gitignore`** (diawali titik, tanpa ekstensi) di folder utama (root) proyek:

```gitignore
# Abaikan file rahasia dan environment variables
.env
.env.*
*.secret

# Abaikan file log
*.log
logs/

# Abaikan folder dependency Python & Node.js
venv/
__pycache__/
node_modules/

# Abaikan file sistem operasi
.DS_Store
Thumbs.db

# Pengecualian: tetap lacak file template meskipun semua .env diabaikan
!.env.example
```

Setelah membuat `.gitignore`, langsung commit dan push file `.gitignore` itu sendiri agar aturan pengabaian berlaku untuk seluruh anggota tim!

### Bagaimana Jika File Rahasia Terlanjur Di-commit?
Menambahkan nama file ke `.gitignore` **tidak otomatis menghapus** file yang sudah terlanjur dilacak Git sebelumnya. Untuk berhenti melacaknya tanpa menghapus file fisik di laptop Anda:

```bash
# Hapus dari tracking Git saja (file di komputer tetap aman)
git rm --cached .env

# Commit penghapusan tracking tersebut
git commit -m "chore: hentikan tracking file .env"
```
> **Penting:** Jika API key atau password asli sudah terlanjur di-`push` ke repo GitHub Public, meng-commit penghapusan saja **tidak cukup** karena masih ada di riwayat commit lama. Segera **cabut/ganti (revoke/rotate)** password atau token tersebut!

---

## 8. Melihat Riwayat Commit (`git log` & `git show`)

Git menyediakan berbagai cara untuk menelusuri sejarah proyek:

```bash
# Melihat daftar riwayat commit secara lengkap
git log

# Tampilan ringkas: 1 commit = 1 baris (sangat sering dipakai!)
git log --oneline

# Melihat visualisasi cabang (branch & merge) dalam bentuk grafik ASCII
git log --oneline --graph --all --decorate

# Membatasi hanya 5 commit terakhir
git log -n 5 --oneline

# Melihat detail perubahan pada satu commit tertentu (ambil hash dari git log)
git show a1b2c3d

# Mencari commit berdasarkan isi pesan commit
git log --grep="login" --oneline

# Melihat siapa yang terakhir mengubah setiap baris di sebuah file
git blame README.md
```
*(Jika tampilan `git log` terlalu panjang dan terminal berhenti di tanda `:`, tekan tombol **`q`** pada keyboard untuk keluar kembali ke prompt).*

---

## 9. Branching & Merging (Bekerja Paralel dengan Aman)

### 9.1 Mengapa Harus Menggunakan Branch?
Bayangkan proyek Anda sudah berjalan baik di branch `main` (versi produksi / stabil). Sekarang Anda ingin membuat fitur baru (`fitur-pembayaran`) yang butuh 3 hari pengerjaan dan mungkin membuat kode error sementara waktu.
- **Tanpa branch:** Anda mengedit langsung di `main`. Kode di `main` jadi rusak dan mengganggu teman setim Anda.
- **Dengan branch:** Anda membuat cabang baru bernama `fitur-pembayaran`. Pekerjaan di cabang ini **terisolasi 100%** dari `main`. Jika fitur sudah selesai dan diuji, barulah digabungkan (*merge*) kembali ke `main`.

```text
main:            (C1) -------- (C2) ------------------- (C5: Merge Commit)
                                 \                     /
fitur-pembayaran:                 (C3) ------ (C4) ---+
```

### 9.2 Perintah Pengelolaan Branch
*(Sejak Git 2.23, `git switch` adalah perintah modern yang lebih jelas untuk berpindah/membuat branch dibandingkan `git checkout`).*

```bash
# Melihat daftar semua branch lokal (* menandakan posisi Anda saat ini)
git branch

# Melihat semua branch lokal maupun yang ada di remote GitHub
git branch -a

# Membuat branch baru DAN langsung berpindah ke branch tersebut
git switch -c fitur-login
# (Cara lama yang masih sering ditemui di tutorial lama: git checkout -b fitur-login)

# Berpindah ke branch yang sudah ada
git switch main

# Mengganti nama branch saat ini
git branch -m nama-branch-baru

# Menghapus branch yang SUDAH di-merge (aman)
git branch -d fitur-login

# Menghapus paksa branch meskipun belum di-merge (hati-hati!)
git branch -D fitur-eksperimen-gagal

# Menghapus branch yang ada di remote GitHub
git push origin --delete fitur-login
```

### 9.3 Menggabungkan Branch (`git merge`)
Misalkan Anda selesai mengerjakan `fitur-login` (sudah di-commit semua) dan ingin menggabungkannya ke `main`:

```bash
# 1. Pindah dulu ke branch PENERIMA (main)
git switch main

# 2. Pastikan main mendapat update terbaru jika kolaborasi
git pull origin main

# 3. Gabungkan branch fitur-login ke dalam main
git merge fitur-login
```

Ada dua jenis merge normal yang otomatis dilakukan Git:
1. **Fast-Forward Merge:** Terjadi jika selama Anda bekerja di `fitur-login`, tidak ada commit baru sama sekali di `main`. Git cukup memajukan penunjuk `main` ke commit terakhir `fitur-login` tanpa membuat merge commit tambahan.
2. **3-Way Merge (Merge Commit):** Terjadi jika `main` juga punya commit baru yang berbeda dengan `fitur-login`. Git akan menggabungkan keduanya dan menciptakan satu commit penggabungan baru.

---

## 10. Memahami & Menyelesaikan Merge Conflict

Jangan panik jika melihat pesan `CONFLICT`! Conflict adalah hal normal saat kolaborasi dan **bukan error sistem**, melainkan cara Git meminta Anda menjadi "hakim" penentu.

### 10.1 Kapan Conflict Terjadi?
Conflict terjadi jika dua branch mengubah **baris yang sama di file yang sama** (atau satu branch menghapus file yang diubah oleh branch lain). Git tidak mau asal menebak versi mana yang benar, jadi Git menghentikan proses merge sementara.

### 10.2 Contoh Output Saat Conflict Terjadi
```text
Auto-merging catatan.txt
CONFLICT (content): Merge conflict in catatan.txt
Automatic merge failed; fix conflicts and then commit the result.
```

Jika Anda membuka file `catatan.txt` di text editor / VS Code, isinya akan terlihat seperti ini:

```text
Judul Dokumen: Belajar Git

<<<<<<< HEAD
Jadwal pertemuan: Hari Senin pukul 19.00 WIB
=======
Jadwal pertemuan: Hari Rabu pukul 20.00 WIB
>>>>>>> fitur-jadwal
```

Cara membacanya:
- Antara `<<<<<<< HEAD` dan `=======`: isi dari branch tempat Anda berada saat ini (misalnya `main`).
- Antara `=======` dan `>>>>>>> fitur-jadwal`: isi dari branch yang sedang Anda gabungkan (`fitur-jadwal`).

### 10.3 Langkah Menyelesaikan Conflict
1. **Buka file yang conflict** (cek daftarnya dengan `git status` — biasanya tertulis `both modified:`).
2. **Edit file secara manual:** Pilih versi atas, atau versi bawah, atau gabungkan keduanya sesuai kebutuhan yang benar.
3. **WAJIB hapus semua baris penanda Git:** `<<<<<<< HEAD`, `=======`, dan `>>>>>>> fitur-jadwal`.
   Contoh hasil akhir yang bersih di `catatan.txt`:
   ```text
   Judul Dokumen: Belajar Git

   Jadwal pertemuan: Hari Senin & Rabu pukul 19.30 WIB
   ```
4. **Simpan file**, lalu masukkan ke staging dan selesaikan merge dengan commit:
   ```bash
   git add catatan.txt
   git commit -m "merge: selesaikan conflict jadwal pada catatan.txt"
   ```
   *(Atau cukup `git commit` tanpa `-m` untuk memakai pesan merge default dari Git).*

> **Ingin membatalkan merge di tengah conflict?**  
> Jika Anda merasa bingung dan ingin mengembalikan kondisi persis sebelum `git merge` dijalankan:
> ```bash
> git merge --abort
> ```

---

## 11. Sinkronisasi Remote & Kolaborasi Tim (Pull Request & Fork)

### 11.1 Perbedaan `git fetch` vs `git pull`
Banyak pemula mengira keduanya sama, padahal sangat berbeda tingkat keamanannya:
- **`git fetch origin`**: Mengunduh informasi commit dan branch terbaru dari GitHub ke lokal **TANPA mengubah file di folder kerja Anda**. Sangat aman untuk mengintip apa yang baru dikerjakan rekan tim.
  - Setelah `git fetch`, Anda bisa mengecek perbedaannya dengan: `git diff main origin/main` atau `git log main..origin/main`.
- **`git pull origin main`**: Melakukan **`git fetch`** lalu langsung menjalankan **`git merge`** ke branch lokal Anda saat ini.

### 11.2 Alur Kerja Tim Profesional: Feature Branch + Pull Request (PR)
Di dunia kerja nyata, developer **dilarang push langsung ke branch `main`**. Alurnya selalu melalui **Pull Request (PR)**:

1. **Sinkronkan `main` lokal:**
   ```bash
   git switch main
   git pull origin main
   ```
2. **Buat branch khusus untuk 1 tugas/fitur:**
   ```bash
   git switch -c feat/halaman-kontak
   ```
3. **Kerjakan kode, `add`, dan `commit` di branch tersebut.**
4. **Push branch tersebut ke GitHub:**
   ```bash
   git push -u origin feat/halaman-kontak
   ```
5. **Buka GitHub (`https://github.com/nikoprabowo/coba_git`):**
   - Akan muncul tombol hijau **"Compare & pull request"**. Klik tombol tersebut.
   - Pastikan arah panahnya benar: `base: main` <- `compare: feat/halaman-kontak`.
   - Tulis judul & deskripsi jelas mengenai perubahan yang Anda buat, lalu klik **Create pull request**.
6. **Code Review & Merge:**
   - Pemilik repo / rekan tim memeriksa perubahan kode di tab *Files changed*, memberi komentar jika perlu revisi.
   - Jika Anda diminta revisi, cukup ubah file di branch lokal `feat/halaman-kontak` -> `commit` -> `git push`, maka PR otomatis ter-update!
   - Jika sudah disetujui, klik **Merge pull request** -> **Confirm merge** -> **Delete branch** di GitHub.
7. **Rapikan repo lokal Anda:**
   ```bash
   git switch main
   git pull origin main
   git branch -d feat/halaman-kontak
   ```

### 11.3 Alur Kontribusi ke Repo Orang Lain: Fork & Pull Request
Jika Anda **tidak memiliki izin tulis (push)** ke repository `https://github.com/nikoprabowo/coba_git`, Anda tidak bisa langsung `git push` ke sana. Gunakan alur **Fork**:

1. Buka `https://github.com/nikoprabowo/coba_git` dan klik tombol **Fork** di kanan atas -> ini membuat salinan repo tersebut di akun GitHub Anda sendiri (misal `https://github.com/teman-anda/coba_git`).
2. **Clone repo hasil Fork** milik Anda sendiri ke laptop:
   ```bash
   git clone https://github.com/teman-anda/coba_git.git
   cd coba_git
   ```
3. Tambahkan repo asli milik mentor sebagai remote kedua bernama **`upstream`** (opsional tapi best practice agar bisa mengambil update terbaru dari mentor):
   ```bash
   git remote add upstream https://github.com/nikoprabowo/coba_git.git
   git remote -v
   ```
4. Buat branch baru (`git switch -c tugas-teman`), ubah/tambah file, `commit`, lalu **`git push -u origin tugas-teman`** (ini mengirim ke Fork Anda, jadi pasti diizinkan!).
5. Buka GitHub, klik **Compare & pull request** -> targetkan dari fork Anda ke `nikoprabowo/coba_git` (`main`).

---

## 12. Membatalkan Kesalahan & Penyelamatan (`restore`, `amend`, `revert`, `reset`, `stash`)

Kesalahan saat coding pasti terjadi. Pilih perintah yang tepat sesuai posisi kesalahannya:

| Situasi Kesalahan | Perintah yang Tepat | Efek terhadap Riwayat |
| :--- | :--- | :--- |
| File baru diedit di folder kerja (belum `git add`), ingin dikembalikan ke kondisi commit terakhir | `git restore <file>` | Perubahan lokal dibuang permanen |
| Sudah terlanjur `git add`, ingin dikeluarkan dari Staging Area (isi file tetap aman) | `git restore --staged <file>` | Hanya batal di-stage |
| Baru saja `git commit`, tapi salah ketik pesan atau lupa ikutkan 1 file | `git commit --amend` | Mengubah commit terakhir *(jangan dipakai jika sudah push ke branch bersama!)* |
| Commit **SUDAH di-`push`** ke GitHub / branch tim, dan ingin dibatalkan | `git revert <hash>` | Membuat **commit baru** yang membalikkan perubahan (AMAN untuk tim!) |
| Commit **BELUM di-`push`** (masih lokal saja), ingin mundur dan menghapus commit tersebut | `git reset --soft / --mixed / --hard` | Menulis ulang riwayat lokal |
| Sedang kerja setengah jalan, tiba-tiba harus pindah branch tanpa mau commit dulu | `git stash` | Menyimpan perubahan ke laci sementara |

### Penjelasan Detail Tiga Perintah Penyelamat Terpenting

#### A. Memperbaiki Commit Terakhir (`git commit --amend`)
Misalkan Anda lupa memasukkan file `gaya.css` atau typo di pesan commit terakhir (dan **belum** `git push`):
```bash
git add gaya.css
git commit --amend -m "feat: tambah halaman profil dan gaya.css"
```

#### B. `git revert` vs `git reset` (Perbedaan Krusial!)
- **`git revert <hash>`** *(Aman untuk proyek bersama)*:
  Tidak menghapus riwayat commit lama, melainkan menciptakan commit baru yang isinya kebalikan dari `<hash>`.
  ```bash
  git log --oneline
  # Misal ingin membatalkan commit b2c3d4e:
  git revert b2c3d4e
  git push
  ```
- **`git reset`** *(Hanya untuk commit lokal yang belum di-push)*:
  - `git reset --soft HEAD~1`: Membatalkan 1 commit terakhir, file Anda tetap ada dan sudah berada di Staging Area (`git add`).
  - `git reset --mixed HEAD~1` (default): Membatalkan 1 commit terakhir, file Anda tetap ada di folder kerja tapi keluar dari Staging Area.
  - `git reset --hard HEAD~1`: **BERBAHAYA!** Membatalkan 1 commit terakhir **DAN menghapus semua perubahan kode di dalamnya secara permanen!** Gunakan hanya jika Anda 100% yakin ingin membuang kerjaan tersebut.

#### C. Menyimpan Kerjaan Sementara (`git stash`)
Skenario: Anda sedang mengedit 3 file di `fitur-a` (belum selesai, jadi belum layak di-commit), tiba-tiba bos minta Anda memperbaiki bug darurat di `main`. Jika Anda langsung `git switch main`, perubahan bisa terbawa atau ditolak Git. Solusinya:

```bash
# 1. Simpan perubahan sementara ke dalam 'stash' (laci rahasia)
git stash push -m "wip: masih kerjakan fitur A"
# (Folder kerja kembali bersih seperti commit terakhir)

# 2. Pindah ke main, perbaiki bug, commit, dan push
git switch main
# ... perbaikan bug ...

# 3. Kembali ke branch fitur-a dan keluarkan kembali kerjaan dari stash
git switch fitur-a
git stash list          # melihat daftar simpanan stash
git stash pop           # mengambil stash terbaru & menghapusnya dari daftar stash
```

*(Catatan: `git stash` secara default hanya menyimpan file yang sudah dilacak Git. Jika ada file baru yang masih `Untracked`, gunakan `git stash -u`).*

---

## 13. Tagging & Rilis Versi (`git tag`)

Tag digunakan untuk menandai titik commit penting, biasanya saat merilis versi aplikasi (misalnya `v1.0.0`, `v1.1.0`):

```bash
# Membuat annotated tag (direkomendasikan karena menyimpan pembuat, tanggal, & pesan)
git tag -a v1.0.0 -m "Rilis versi pertama aplikasi"

# Melihat daftar tag
git tag

# Mengirim tag ke GitHub (git push biasa TIDAK otomatis mengirim tag!)
git push origin v1.0.0
# atau kirim semua tag sekaligus:
git push origin --tags
```

---

## 14. Cheat Sheet & Troubleshooting Masalah Umum

### 14.1 Tabel Ringkasan Perintah Git

| Kategori | Perintah | Fungsi |
| :--- | :--- | :--- |
| **Setup** | `git config --global user.name "Nama"` | Set nama pembuat commit |
| | `git config --global user.email "Email"` | Set email pembuat commit |
| **Mulai** | `git init` | Jadikan folder saat ini repo Git |
| | `git clone <url>` | Salin repo dari GitHub ke lokal |
| **Dasar** | `git status` | Cek status file (untracked/modified/staged) |
| | `git add <file>` / `git add .` | Masukkan perubahan ke Staging Area |
| | `git commit -m "pesan"` | Simpan snapshot ke repo lokal |
| | `git diff` / `git diff --staged` | Lihat detail perubahan baris kode |
| **Riwayat** | `git log --oneline --graph --all` | Lihat riwayat & grafik branch |
| **Branch** | `git branch` | Lihat semua branch lokal |
| | `git switch -c <nama>` | Buat branch baru & langsung pindah |
| | `git switch <nama>` | Pindah ke branch lain |
| | `git merge <branch>` | Gabungkan `<branch>` ke branch aktif |
| | `git branch -d <nama>` | Hapus branch yang sudah di-merge |
| **Remote** | `git remote -v` | Cek alamat remote repository |
| | `git push -u origin <branch>` | Upload branch pertama kali ke GitHub |
| | `git push` | Upload commit baru ke GitHub |
| | `git fetch` | Ambil info update dari GitHub tanpa merge |
| | `git pull` | Ambil & langsung gabung update dari GitHub |
| **Undo** | `git restore <file>` | Buang perubahan lokal (belum di-stage) |
| | `git restore --staged <file>` | Keluarkan file dari Staging Area |
| | `git revert <hash>` | Batalkan commit lama dengan commit baru |
| | `git stash` / `git stash pop` | Simpan / keluarkan kerjaan sementara |

### 14.2 Masalah yang Sering Dialami Pemula & Solusinya

1. **Error: `fatal: not a git repository (or any of the parent directories): .git`**
   - **Penyebab:** Anda menjalankan perintah Git di luar folder proyek (lupa `cd` masuk ke folder repo setelah `clone` atau `init`).
   - **Solusi:** Cek posisi dengan `pwd`, lalu `cd nama-folder-proyek`.

2. **Error: `! [rejected] main -> main (non-fast-forward)` / `Updates were rejected because the remote contains work that you do not have locally`**
   - **Penyebab:** Di GitHub sudah ada commit baru (misalnya edit langsung di web atau di-push teman Anda) yang belum ada di komputer Anda.
   - **Solusi:** Tarik dulu perubahannya lalu push ulang:
     ```bash
     git pull origin main
     # (jika ada conflict, selesaikan dulu lalu commit)
     git push origin main
     ```

3. **Error: `remote: Support for password authentication was removed on August 13, 2021`**
   - **Penyebab:** Anda memasukkan password akun web GitHub di terminal.
   - **Solusi:** Gunakan **Git Credential Manager** (login browser), **Personal Access Token (PAT)** sebagai pengganti password, atau gunakan **SSH Key**.

4. **Terjebak di tampilan editor teks aneh (Vim) setelah `git commit` lupa `-m` atau saat `git merge`**
   - **Ciri-ciri:** Muncul layar penuh tulisan `# Please enter the commit message...` dan keyboard terasa tidak merespons biasa.
   - **Solusi Keluar dari Vim:**
     1. Tekan tombol **`Esc`** beberapa kali.
     2. Ketik **`:wq`** lalu tekan **`Enter`** (untuk menyimpan & keluar), **ATAU** ketik **`:q!`** lalu tekan **`Enter`** (untuk keluar tanpa menyimpan/membatalkan commit).

5. **Status: `HEAD detached at <hash>`**
   - **Penyebab:** Anda melakukan `git checkout <hash-commit>` sehingga tidak berada di branch mana pun. Jika Anda commit di sini, commit bisa hilang saat pindah branch.
   - **Solusi:**
     - Jika belum membuat commit apa-apa: cukup `git switch main`.
     - Jika sudah terlanjur membuat commit penting di sana: langsung selamatkan menjadi branch baru dengan `git switch -c branch-penyelamat`.

6. **Salah bekerja dan baru sadar masih di branch `main` (belum di-commit)**
   - **Solusi:** Jangan panik! Perubahan yang belum di-commit bisa langsung dibawa ke branch baru:
     ```bash
     git switch -c fitur-baru
     # Lalu commit seperti biasa di fitur-baru! main Anda tetap bersih.
     ```
