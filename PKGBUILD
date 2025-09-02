pkgname=libpng
pkgver=1.6.50
pkgrel=1
pkgdesc="A collection of routines used to create PNG format graphics files"
arch=('x86_64')
url="http://www.libpng.org/pub/png/libpng.html"
license=('custom')
depends=(
    'bash'
    'zlib'
)
source=(https://downloads.sourceforge.net/${pkgname}/${pkgname}-${pkgver}.tar.xz
    https://downloads.sourceforge.net/sourceforge/libpng-apng/libpng-1.6.47-apng.patch.gz)
sha256sums=(4df396518620a7aa3651443e87d1b2862e4e88cad135a8b93423e01706232307
    5b086fafe7e12784b28693e19a5bcf68677a8c52947115712a56c3d123944f6f)

prepare() {
    cd ${pkgname}-${pkgver}

    gzip -cd ${srcdir}/libpng-1.6.47-apng.patch.gz | patch -p1
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    install -vdm755 ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
    cp -v README libpng-manual.txt ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}

    cd contrib/pngminus

    make PNGLIB_SHARED="-L${pkgdir}/usr/lib64 -lpng" CFLAGS="${CFLAGS}" LDFLAGS="${LDFLAGS}" png2pnm pnm2png

    install -m0755 png2pnm pnm2png ${pkgdir}/usr/bin/

}
