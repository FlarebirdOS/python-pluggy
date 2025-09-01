pkgname=python-pluggy
pkgver=1.6.0
pkgrel=1
pkgdesc="Plugin and hook calling mechanisms for python"
arch=('x86_64')
url="https://github.com/pytest-dev/pluggy"
license=('MIT')
depends=('python')
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools-scm'
    'python-setuptools'
    'python-wheel'
)
source=(https://github.com/pytest-dev/pluggy/archive/${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(d35ec78be56dae9fd736e1378a2c3c176fd2aefd9daefc209abeab569c2732ee)

build() {
    cd ${pkgname#*-}-${pkgver}

    export SETUPTOOLS_SCM_PRETEND_VERSION_FOR_PLUGGY=${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer --destdir=${pkgdir} dist/*.whl
}
