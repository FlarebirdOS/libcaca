pkgname=libcaca
pkgver=0.99.beta20
pkgrel=1
pkgdesc="Color ASCII art library"
arch=('x86_64')
url="http://caca.zoy.org/wiki/libcaca"
license=('WTFPL')
depends=(
    'freeglut'
    'gcc-libs'
    'glibc'
    'glu'
    'imlib2'
    'libglvnd'
    'libx11'
    'ncurses'
    'slang'
    'zlib'
)
makedepends=(
    'doxygen'
    'git'
    'pango'
    'python'
)
source=(git+ssh://git@github.com/cacalabs/libcaca.git#tag=v${pkgver}
    libcaca-0.99.beta20-CVE-2022-0856.patch)
sha256sums=(dd11f9aa3038792a8e69979296a4cdbdfb0e7752d85fda0a4f3b4ff3f7847bfb
    242308d530e20f018c1a275a90c0697b107bf2bfd28e928610bbbe80707bdeef)

prepare() {
    cd ${pkgname}

    # Prevent a divide-by-zero by checking for a zero width or height
    # https://github.com/cacalabs/libcaca/pull/66
    git apply -3 ${srcdir}/libcaca-0.99.beta20-CVE-2022-0856.patch

    autoreconf -fi
}

build() {
    cd ${pkgname}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}

    make DESTDIR=${pkgdir} install
}
