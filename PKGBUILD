pkgname=xdg-desktop-portal-kde
pkgver=6.5.0
pkgrel=1
pkgdesc="A backend implementation for xdg-desktop-portal using Qt/KF6"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'gcc-libs'
    'glibc'
    'kconfig'
    'kcoreaddons'
    'kcrash'
    'kglobalaccel'
    'kguiaddons'
    'kiconthemes'
    'ki18n'
    'kio'
    'kio-fuse'
    'kirigami'
    'kirigami-addons'
    'kitemviews'
    'knotifications'
    'kpipewire'
    'kservice'
    'kstatusnotifieritem'
    'kwayland'
    'kwindowsystem'
    'libxkbcommon'
    'plasma-workspace'
    'qt6-qtbase'
    'qt6-qtdeclarative'
    'wayland'
    'xdg-desktop-portal'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'plasma-wayland-protocols'
    'wayland-protocols'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(f5a44853b2e6d0858a8628038aee8bff6d84b1ec25b04ee7a961d73e962619b7)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
