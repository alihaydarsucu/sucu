# Maintainer: Ali Haydar Sucu <alihaydarsucu@gmail.com>
pkgname=sucu
pkgver=0.5.0
pkgrel=1
pkgdesc="A command-line assistant for Linux beginners (Arch, Debian/Ubuntu, Fedora, openSUSE)"
arch=('any')
url="https://github.com/alihaydarsucu/sucu"
license=('LicenseRef-MITNC-1.0')
depends=(
  'bash' 'sudo' 'util-linux' 'procps-ng' 'systemd' 'iproute2'
  'iputils' 'shadow' 'pacman' 'coreutils' 'gawk' 'sed' 'grep'
)
optdepends=(
  'neofetch: nicer system overview display'
  'btop: live process/CPU monitoring'
  'iotop-c: disk I/O monitoring'
  'nload: network traffic monitoring'
  'yay: AUR helper support'
  'paru: AUR helper support'
)

source=("sucu" "LICENSE")
md5sums=('SKIP' 'SKIP')

package() {
  install -Dm755 "$srcdir/sucu" "$pkgdir/usr/bin/sucu"
  install -Dm644 "$srcdir/LICENSE" "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}