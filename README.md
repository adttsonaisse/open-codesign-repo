# open-codesign-repo

Repository `pacman` custom untuk Arch Linux yang berisi paket **`open-codesign-bin`** (rilis stable dari [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign)).

Paket ini dibuat dengan mengemas ulang file `.deb` resmi (`open-codesign-<ver>-x64.deb`) dari rilis stable upstream menjadi `.pkg.tar.zst` tanpa kompilasi ulang dan tanpa `debtap` — cukup ekstrak `data.tar.*` memakai `bsdtar`, lalu menyertakan lisensi MIT upstream.

Satu workflow GitHub Actions berjalan setiap 4 jam (dan bisa dipicu manual lewat **Actions -> Build & publish open-codesign-repo -> Run workflow**):

1. cek rilis stable terbaru upstream lewat GitHub API (`releases/latest`);
2. kalau versinya berubah (atau asset/DB belum terbit), perbarui `pkgver`, `source`, dan `sha256sums` di `PKGBUILD`;
3. build di container `archlinux:base-devel` sebagai user non-root;
4. buat database `pacman` dengan `repo-add`;
5. ubah symlink `.db` dan `.files` jadi file biasa (GitHub Releases tidak menyimpan symlink);
6. upload paket + database ke **satu tag tetap bernama `repo`**;
7. commit `PKGBUILD` ke branch `main`.

Karena tag-nya tetap, URL di `pacman.conf` tidak pernah berubah.

## Install

### 1. Tambahkan repo ke `/etc/pacman.conf`

Taruh di bagian bawah `/etc/pacman.conf`:

```ini
[open-codesign-repo]
SigLevel = Optional TrustAll
Server = https://github.com/adttsonaisse/open-codesign-repo/releases/download/repo
```

`SigLevel = Optional TrustAll` diperlukan karena database dan paket di repo ini tidak ditandatangani dengan kunci PGP.

### 2. Sinkronkan database dan install

```bash
sudo pacman -Syu open-codesign-bin
```

> Hindari menjalankan `pacman -Sy` diikuti `pacman -S <paket>` secara terpisah dalam jangka panjang karena berisiko menyebabkan *partial upgrade*. Memakai `pacman -Syu` sekali jalan lebih aman.

### 3. Jalankan

```bash
open-codesign
```

Atau lewat menu aplikasi (`Open CoDesign`).

Paket ini hanya tersedia untuk arsitektur `x86_64` / `amd64`.

## Update

Workflow terjadwal otomatis mengecek rilis stable baru setiap 4 jam. Untuk memperbarui paket di sistem kamu:

```bash
sudo pacman -Syu
```

## Build Lokal

Kalau ingin mencoba build paket secara manual di Arch Linux:

```bash
makepkg --noconfirm --clean --nodeps
```
