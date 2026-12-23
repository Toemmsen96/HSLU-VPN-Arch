# Maintainer: Toemmsen96 <147745097+Toemmsen96@users.noreply.github.com>

# Newest installer from https://softwaredownload.hslu.ch: the .zip as downloaded, or the .deb from it
_installer=$(ls ps-pulse-linux-*-64bit-installer.{zip,deb} 2>/dev/null | sort -V | tail -n1)
_installer=${_installer:-ps-pulse-linux-VERSION-64bit-installer.zip}
_deb="${_installer%.*}.deb"

pkgname=hslu-pulsesecure
pkgver=0.0.3
pkgrel=1
pkgdesc='Ivanti Secure Access Client for HSLU'
arch=(x86_64)
license=(custom)
url='https://www.pulsesecure.net/'
depends=(gcc-libs gnome-keyring openssl curl dbus libbsd dmidecode gtkmm3 webkit2gtk-4.1 psmisc libsoup3 nss)
install=${pkgname}.install
source=(EULA.txt)
source_x86_64=("$_installer")
sha256sums=('823b298db462d9963148888287ebde2eb013c9b7d0635f3893d18a35776fa8c3')
sha256sums_x86_64=('SKIP')
options=(!strip !debug)
conflicts=(pulse-connect-secure pulse-secure)

prepare() {
    cd "$srcdir"
    # makepkg already unpacked the .zip, if that is what was supplied
    bsdtar -xf "$_deb" data.tar.zst
    bsdtar -xf data.tar.zst

    # Upstream ships the UI under a staging name and renames it in the .deb's postinst
    mv opt/pulsesecure/bin/pulseUI.webkit41 opt/pulsesecure/bin/pulseUI
}

package() {
    install -Dm644 EULA.txt "$pkgdir"/usr/share/licenses/$pkgname/EULA.txt

    for d in $(find opt/pulsesecure -type d); do
        install -dm755 "$d" "$pkgdir"/"$d";
    done
    for f in $(find opt/pulsesecure/bin -type f); do
        install -Dm755 "$f" "$pkgdir"/"$f";
    done
    for f in $(find opt/pulsesecure/lib -type f); do
        install -Dm755 "$f" "$pkgdir"/"$f";
    done
    for f in $(find opt/pulsesecure/resource -type f); do
        install -Dm644 "$f" "$pkgdir"/"$f";
    done
    install -Dm644 usr/share/man/man1/pulse.1.gz "$pkgdir"/usr/share/man/man1/pulse.1.gz

    # we move service unit file to /usr/lib/systemd/system due to pacman limitation
    install -Dm644 lib/systemd/system/pulsesecure.service "$pkgdir"/usr/lib/systemd/system/pulsesecure.service

    mkdir -p "$pkgdir"/usr/share/applications/ "$pkgdir"/usr/share/dbus-1/system.d/ "$pkgdir"/opt/pulsesecure/lib/JUNS/interfaces
    mkdir -p "$pkgdir"/var/lib/pulsesecure/pulse
    install -Dm644 usr/share/applications/pulse.desktop "$pkgdir"/usr/share/applications/pulse.desktop
    ln -s /opt/pulsesecure/lib/JUNS/net.psecure.pulse.conf "$pkgdir"/usr/share/dbus-1/system.d/net.psecure.pulse.conf
    mkdir -p "$pkgdir"/etc/pki/ca-trust/extracted/openssl
    ln -sf /etc/ca-certificates/extracted/ca-bundle.trust.crt "$pkgdir"/etc/pki/ca-trust/extracted/openssl/ca-bundle.trust.crt
    for f in $(find opt/pulsesecure/lib/JUNS/interfaces -type l); do
        ln -s $(readlink $f) "$pkgdir"/"$f" ;
    done
}
