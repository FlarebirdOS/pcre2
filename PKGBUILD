pkgname=pcre2
pkgver=10.46
pkgrel=1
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
source=(https://github.com/PCRE2Project/pcre2/releases/download/${pkgname}-${pkgver}/${pkgname}-${pkgver}.tar.bz2)
sha256sums=(15fbc5aba6beee0b17aecb04602ae39432393aba1ebd8e39b7cabf7db883299f)

build() {
    cd ${pkgname}-${pkgver}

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

check() {
    cd ${pkgname}-${pkgver}

    make -j1 check
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
