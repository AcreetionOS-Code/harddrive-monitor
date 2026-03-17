# Maintainer: Darren
pkgname=cinnamon-desklet-harddrive-monitor
pkgver=1.0
pkgrel=1
pkgdesc="Cinnamon desklet to monitor hard drive / SSD read and write speeds"
arch=('any')
url="https://gitlab.acreetionos.org/cobra3282000/harddrive-monitor"
license=('GPL3')
depends=('cinnamon')
source=()
sha256sums=()

_uuid="harddrive-monitor@darren"
_desklet_dir="/usr/share/cinnamon/desklets/${_uuid}"

package() {
    install -dm755 "${pkgdir}${_desklet_dir}"

    for f in desklet.js metadata.json settings-schema.json stylesheet.css; do
        install -Dm644 "${startdir}/${_uuid}/${f}" "${pkgdir}${_desklet_dir}/${f}"
    done
}
