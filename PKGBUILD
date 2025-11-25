# Maintainer: foo <foo(at)example(dot)org>
# Contributor: bar <bar(at)example(dot)org>

_pkgbase=amd-sfh-asus-lid
pkgname=amd-sfh-asus-lid-dkms
pkgver=1
pkgrel=1
pkgdesc="A patched amd_smh module to support lid angle sensor on ASUS laptops (DKMS)"
arch=('x86_64')
url="https://www.example.org/"
license=('GPL2')
depends=('dkms')
install=${pkgname}.install
source=("${_pkgbase}.tar.gz"
        'dkms.conf'
        "${pkgname}.conf"
        "asus-lid.patch"
        )
md5sums=('274a2d88d373bf266d33a351487839cd'
         '618f09e1e2e2e6b925b91af4c2ae515f'
         'edb638aef20f72a1ab6c7101ae648ce1'
         '15743d24a66b513ab5a1d3300869550f')

prepare() {
  cd ${_pkgbase}

  # Patch
  echo "srcdir: ${srcdir}"
  echo "pwd: $(pwd)"
  patch -p1 -i "${srcdir}"/asus-lid.patch
}

package() {
  # Copy dkms.conf
  install -Dm644 dkms.conf "${pkgdir}"/usr/src/${_pkgbase}-${pkgver}/dkms.conf

  # Set name and version
  sed -e "s/@_PKGBASE@/${_pkgbase}/" \
      -e "s/@PKGVER@/${pkgver}/" \
      -i "${pkgdir}"/usr/src/${_pkgbase}-${pkgver}/dkms.conf

  # Copy sources (including Makefile)
  cp -r ${_pkgbase}/* "${pkgdir}"/usr/src/${_pkgbase}-${pkgver}/

  # Blacklists conflicting module
  install -Dm644 ${pkgname}.conf "${pkgdir}/usr/lib/modprobe.d/${pkgname}.conf"
}
