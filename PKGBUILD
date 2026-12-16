
# Maintainer: Saeed Badreldin
# Nema Desktop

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
