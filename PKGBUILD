# Maintainer: Davide Galassi <davxy@datawok.net>
pkgname=corral
pkgver=0.1.1
pkgrel=1
pkgdesc="Limit the blast radius of agents, builds and scripts"
arch=('any')
url="https://github.com/davxy/corral"
license=('MIT')
depends=('python' 'bubblewrap')
optdepends=('passt: the private network mode'
            'iproute2: the private network mode'
            'wireguard-tools: the --vpn option')
source=("$pkgname-$pkgver.tar.gz::$url/archive/refs/tags/v$pkgver.tar.gz")
# Run 'updpkgsums' once the tag exists.
sha256sums=('SKIP')

package() {
    cd "$pkgname-$pkgver"
    install -Dm755 corral "$pkgdir/usr/bin/corral"
    install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
    install -Dm644 README.md "$pkgdir/usr/share/doc/$pkgname/README.md"
}
