pkgname=bibble
pkgver=0.3.0
pkgrel=1
pkgdesc="Bibble SDK"
arch=('x86_64')
url="https://github.com/JannikBulow/Bibble"
license=('Apache-2.0')
makedepends=('cmake' 'git' 'ninja' 'gcc' 'nasm')
depends=()

source=("$pkgname-$pkgver.tar.gz::$url/archive/refs/tags/v$pkgver.tar.gz")
sha256sums=('14655a1064193cd88afd3c7e87fb9dae066d6a8f3246a2a70543c3055b74cf79')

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
