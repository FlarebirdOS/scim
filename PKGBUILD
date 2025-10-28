pkgname=scim
pkgver=1.4.18
pkgrel=1
pkgdesc="Input method user interface and development platform"
arch=('x86_64')
url="https://github.com/scim-im/scim"
license=('LGPL-2.1-or-later')
depends=(
    'libtool'
    'gtk3'
)
makedepends=('intltool')
backup=(
    etc/scim/config
    etc/scim/global
)
install=${pkgname}.install
source=(https://github.com/scim-im/scim/archive/${pkgver/${pkgname}-${pkgver}}.tar.gz
    scim_panel_gtk-emacs-cc-style.patch
    scim-fixes-compile.patch)
sha256sums=(072d79dc3c7277b8e8fcb1caf1a83225c3bf113d590f314b85ae38024427a228
    bb4e004cb560ddd09f2c1b1f6988ab55f47a3e647261511bdc211d8444303d99
    f63b51d3303260ce90ba65d7135e1a0db35604da3482086d75033a52cb77ad55)

prepare() {
    cd ${pkgname}-${pkgver}

    patch -Np1 -i ${srcdir}/scim_panel_gtk-emacs-cc-style.patch
    patch -Np1 -i ${srcdir}/scim-fixes-compile.patch

    ./bootstrap
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --disable-static
        --enable-ld-version-script
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
