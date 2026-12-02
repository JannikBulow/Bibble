pkgname=bibble
pkgver=0.3.1
pkgrel=1
pkgdesc="Bibble SDK"
arch=('x86_64')
url="https://github.com/JannikBulow/Bibble"
license=('Apache-2.0')
makedepends=('cmake' 'git' 'ninja' 'gcc' 'nasm')
depends=()

source=("$pkgname-$pkgver.tar.gz::$url/archive/refs/tags/v$pkgver.tar.gz")
sha256sums=('22957354128c01cd0d2668d6d0bb6a9ef2606d836c32fbab0fe3241ccf19b3a0')

build() {
    cmake -S "$srcdir/Bibble-$pkgver" \
          -B "$srcdir/Bibble-$pkgver/build" \
          -DCMAKE_BUILD_TYPE=Release \
          -DCMAKE_INSTALL_PREFIX=/usr \
          -DBUILD_TESTING=OFF \
          -DINSTALL_GTEST=OFF

    cmake --build "$srcdir/Bibble-$pkgver/build" --parallel
}

package() {
    DESTDIR="$pkgdir" cmake --install "$srcdir/Bibble-$pkgver/build"
    install -Dm644 "$startdir/LICENSE" "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
