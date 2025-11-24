pkgname=pcre2
pkgver=10.47
pkgrel=2
pkgdesc="A library that implements Perl 5-style regular expressions. 2nd version"
arch=('x86_64')
url="https://www.pcre.org/"
license=(
    'BSD-2-Clause'
    'BSD-3-Clause WITH PCRE2-exception')
depends=(
    'bzip2'
    'glibc'
    'readline'
    'zlib'
)
makedepends=('git')
source=(git+ssh://git@github.com/PCRE2Project/pcre2.git#tag=${pkgname}-${pkgver}
    git+ssh://git@github.com/zherczeg/sljit.git)
sha256sums=(dab9141d2d407c32fc9d3b3d58687aa670b4e0f3e75e2dc191cf078d0114a831
    SKIP)

prepare() {
    cd ${pkgname}

    git submodule init
    git config submodule."deps/sljit".url ${srcdir}/sljit
    git -c protocol.file.allow=always submodule update

    ./autogen.sh
}

build() {
    cd ${pkgname}

    local configure_args=(
        --enable-unicode
        --enable-jit
        --enable-pcre2-16
        --enable-pcre2-32
        --enable-pcre2grep-libz
        --enable-pcre2grep-libbz2
        --enable-pcre2test-libreadline
        --disable-static
        --docdir=/usr/share/doc/${pkgname}-${pkgver}
        ${configure_options}
    )

    CFLAGS+=" -ffat-lto-objects"
    CXXFLAGS+=" -ffat-lto-objects"

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}

    make DESTDIR=${pkgdir} install
}
