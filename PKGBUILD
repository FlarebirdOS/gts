pkgname=gts
pkgver=0.7.6.121130
pkgrel=1
pkgdesc="Provides useful functions to deal with 3D surfaces meshed with interconnected triangles"
arch=('x86_64')
url="http://gts.sourceforge.net/"
license=('LGPL-3.0-or-later')
depends=(
    'glib2'
    'netpbm'
)
source=(http://gts.sourceforge.net/tarballs/gts-snapshot-${pkgver##*.}.tar.gz)
sha256sums=(c23f72ab74bbf65599f8c0b599d6336fabe1ec2a09c19b70544eeefdc069b73b)

prepare() {
    cd gts-snapshot-${pkgver##*.}

    autoreconf -fiv
}

build() {
    cd gts-snapshot-${pkgver##*.}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd gts-snapshot-${pkgver##*.}

    make DESTDIR=${pkgdir} install
}
