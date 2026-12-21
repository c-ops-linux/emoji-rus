pkgname=emoji-rus
pkgver=1.0.0
pkgrel=1
pkgdesc="Скрипт для установки эмодзи-шрифта с флагом Башкортостана и регионов России"
arch=('any')
url="https://github.com/c-ops-linux/emoji-rus"
license=('MIT')
depends=('fontconfig')
makedepends=('git')
source=("git+https://github.com/c-ops-linux/emoji-rus.git")
sha256sums=('SKIP')

package() {
    cd "$srcdir/emoji-rus"
    install -Dm755 install-bashkortostan-flag.sh "$pkgdir/usr/bin/install-bashkortostan-flag"
}
