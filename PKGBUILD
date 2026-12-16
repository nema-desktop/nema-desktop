# Helwan Linux Distro Product
# Maintainer        : Saeed Badreldin (sma Coding Channel)
# Project Name      : Nema Desktop
# Project Repsitory : https://github.com/nema-desktop
# Distro Repsitory  : https://github.com/helwan-linux
# Website           : https://helwan-linux.github.io/helwanlinux/
# E-mail            : helwanlinux@gmail.com

pkgname=nema
pkgver=0.0.1
pkgrel=1
pkgdesc="Nema Desktop Environment"
arch=('any')
url="https://github.com/nema-desktop/nema-desktop"
license=('GPL-3.0-or-later')

depends=(
    #Windows Manager
    'icewm'

    #Other Packages
    'picom'
    'dunst'
    'network-manager-applet'

    #Nema Packages
    'nema-desktop'
    'nema-panel'
    'nema-start'
    'nema-wallpaper'

    #Helwan Packages
    'hpi'
)

package() {
    install -d "$pkgdir/usr/share/doc/nema"

    cat > "$pkgdir/usr/share/doc/nema/README" <<'EOF'
Nema Desktop

Complete Nema desktop environment.
EOF
}
