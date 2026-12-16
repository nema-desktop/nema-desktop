
# Maintainer: Saeed Badreldin
# Nema Desktop

pkgname=nema-desktop
pkgver=0.0.1
pkgrel=1
pkgdesc="Nema Desktop Environment"
arch=('any')
url="https://github.com/nema-desktop/nema-desktop"
license=('GPL-3.0-or-later')

depends=(
    'icewm'
    'picom'
    'dunst'
    'network-manager-applet'
    'nema-panel'
    'nema-start'
    'nema-wallpaper'
)

package() {
    install -d "$pkgdir/usr/share/doc/nema-desktop"

    cat > "$pkgdir/usr/share/doc/nema-desktop/README" <<'EOF'
Nema Desktop

Complete Nema desktop environment.
EOF
}
