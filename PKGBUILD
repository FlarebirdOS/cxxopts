pkgname=cxxopts
pkgver=3.3.1
pkgrel=1
pkgdesc="Lightweight C++ command line option parser"
arch=('x86_64')
url="https://github.com/jarro2783/cxxopts"
license=('MIT')
makedepends=('cmake')
source=(https://github.com/jarro2783/cxxopts/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(3bfc70542c521d4b55a46429d808178916a579b28d048bd8c727ee76c39e2072)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
