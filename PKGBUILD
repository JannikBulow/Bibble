pkgname=bibble
pkgver=0.3.3
pkgrel=1
pkgdesc="Bibble SDK"
arch=('x86_64')
url="https://github.com/JannikBulow/Bibble"
license=('Apache-2.0')
makedepends=('cmake' 'git' 'ninja' 'gcc' 'nasm')
depends=()

source=("$pkgname-$pkgver.tar.gz::$url/archive/refs/tags/v$pkgver.tar.gz")
sha256sums=('0e2023acb87a39284b747b6ff8b783f2aec2dccd24cced6c716e64712bc3f2cb')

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
