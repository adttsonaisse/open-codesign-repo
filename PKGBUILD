# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
# Repack dari .deb resmi upstream. Tidak memakai debtap dan tidak build dari source.

pkgname=open-codesign-bin
pkgver=0.5.1
pkgrel=1
pkgdesc='Prompt-to-design desktop app for HTML prototypes, slide decks, and marketing assets (repack dari .deb resmi Open CoDesign)'
arch=('x86_64')
url='https://github.com/OpenCoworkAI/open-codesign'
license=('MIT')
provides=('open-codesign')
conflicts=('open-codesign')
depends=(
  'alsa-lib'
  'at-spi2-core'
  'gtk3'
  'hicolor-icon-theme'
  'libnotify'
  'libsecret'
  'libxss'
  'libxtst'
  'mesa'
  'nss'
  'util-linux-libs'
  'xdg-utils'
)
optdepends=(
  'libappindicator-gtk3: dukungan ikon system tray'
)
options=('!strip' '!debug')
noextract=("open-codesign-${pkgver}-x64.deb")
source=(
  "open-codesign-${pkgver}-x64.deb::https://github.com/OpenCoworkAI/open-codesign/releases/download/v0.5.1/open-codesign-0.5.1-x64.deb"
  "${pkgname}-${pkgver}-LICENSE::https://raw.githubusercontent.com/OpenCoworkAI/open-codesign/v0.5.1/LICENSE"
)
sha256sums=(
  '96cda5db5cb8f62866675dc9892dc3195645bc1deff897ed71d2f11c21ed45ec'
  'b237bbed868a994070382dbe91b21e37bd3df8110490d351fc98892fe3d847e2'
)

_deb="open-codesign-${pkgver}-x64.deb"

prepare() {
  cd "$srcdir"

  # File .deb adalah arsip ar. Keluarkan control.tar.* dan data.tar.*
  bsdtar -xf "$_deb"
}

package() {
  cd "$srcdir"

  if ! compgen -G 'data.tar.*' > /dev/null; then
    echo 'data.tar.* tidak ditemukan setelah ekstraksi .deb' >&2
    return 1
  fi

  # Isi data.tar.* langsung dipindahkan ke pkgdir
  bsdtar -xf data.tar.* -C "$pkgdir"

  # Semua direktori bisa dibaca/dilalui
  find "$pkgdir" -type d -exec chmod 755 {} +

  # File yang di .deb memang ber-execute bit: pertahankan execute bit-nya
  find "$pkgdir" -type f -perm /111 -exec chmod a+x {} +

  # Shared library & native Node addon ikut perlu +x supaya dlopen bekerja
  find "$pkgdir" -type f \( -name '*.so' -o -name '*.so.*' -o -name '*.node' \) -exec chmod a+x {} +

  # .desktop dan aset data tidak boleh executable
  find "$pkgdir" -type f \( -name '*.desktop' -o -name '*.png' -o -name '*.svg' -o -name '*.json' -o -name '*.ico' -o -name '*.html' -o -name '*.dat' -o -name '*.pak' -o -name '*.yml' -o -name '*.txt' -o -name '*.xml' \) -exec chmod 644 {} +

  # Hilangkan write bit untuk group/other pada non-symlink
  find "$pkgdir" ! -type l -exec chmod go-w {} +

  # Arch Linux mendukung unprivileged user namespaces secara default,
  # jadi chrome-sandbox cukup 0755 (tanpa SUID).
  find "$pkgdir/opt" -maxdepth 2 -type f -name 'chrome-sandbox' -exec chmod 755 {} + 2>/dev/null || true

  # Entry point di /usr/bin wajib executable
  if [[ -d "$pkgdir/usr/bin" ]]; then
    find "$pkgdir/usr/bin" -type f -exec chmod 755 {} +
  fi

  # .deb electron-builder tidak menyertakan /usr/bin/open-codesign di data.tar.*.
  # Deteksi path binary dari .desktop, lalu fallback ke /opt/**/open-codesign.
  local exec_path=""
  local desktop
  desktop=$(find "$pkgdir/usr/share/applications" -maxdepth 1 -name '*.desktop' -print -quit 2>/dev/null || true)
  if [[ -n "$desktop" ]]; then
    exec_path=$(sed -n 's/^Exec=//p' "$desktop" | head -n1 | sed -E 's/^"([^"]+)".*/\1/; s/^([^ ]+).*/\1/')
  fi
  if [[ -z "$exec_path" || ! -e "$pkgdir$exec_path" ]]; then
    local found_bin
    found_bin=$(find "$pkgdir/opt" -maxdepth 2 -type f -name 'open-codesign' -print -quit 2>/dev/null || true)
    if [[ -n "$found_bin" ]]; then
      exec_path="${found_bin#"$pkgdir"}"
    fi
  fi

  if [[ -z "$exec_path" || ! -e "$pkgdir$exec_path" ]]; then
    echo 'Binary open-codesign tidak ditemukan di dalam paket' >&2
    return 1
  fi

  chmod 755 "$pkgdir$exec_path"
  mkdir -p "$pkgdir/usr/bin"
  ln -sfn "$exec_path" "$pkgdir/usr/bin/open-codesign"

  # Fallback ikon di /usr/share/pixmaps jika hicolor memakai ukuran non-standar
  local icon_file
  icon_file=$(find "$pkgdir/usr/share/icons/hicolor" -type f -name 'open-codesign.png' -print -quit 2>/dev/null || true)
  if [[ -n "$icon_file" && ! -e "$pkgdir/usr/share/pixmaps/open-codesign.png" ]]; then
    mkdir -p "$pkgdir/usr/share/pixmaps"
    ln -sfn "${icon_file#"$pkgdir"}" "$pkgdir/usr/share/pixmaps/open-codesign.png"
  fi

  # Pasang lisensi MIT upstream
  install -Dm644 "${pkgname}-${pkgver}-LICENSE" "$pkgdir/usr/share/licenses/${pkgname}/LICENSE"
}
