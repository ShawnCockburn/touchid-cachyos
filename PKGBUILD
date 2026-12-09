# Maintainer: Shawn Cockburn

pkgname=t2-touchid
_commit=6915384500c59c7ac4842977a40b4269f122bdbc
pkgver=0.1.0.r985.g6915384
pkgrel=2
pkgdesc='Apple T2 Touch ID bridge for fprintd'
arch=('x86_64')
url='https://github.com/kaiT2en/KaiT2en-Fedora'
license=('GPL-3.0-or-later AND 0BSD')
depends=('bash' 'coreutils' 'fprintd' 'glibc' 'iproute2' 'iputils' 'libgcc' 'libinput' 'systemd-libs')
makedepends=('cargo')
options=('!debug')
backup=('etc/kait2en/t2-touchid.conf')
source=("KaiT2en-Fedora-$_commit.tar.gz::$url/archive/$_commit.tar.gz"
        't2-touchid-pam'
        't2-touchid-pam-test'
        'LICENSE')
sha256sums=('41569eb0c8aa0343b2ba84900e788597ceda729f7b957e9c440fe868f5d8d8b4'
            'f41ae2f9240e6e076cc064b72d08a5e4e99c5ab60e66b61580c4c4d26738930a'
            '4cbf17ae09588506d5544d8d217ff375e4f1dfeef71e87e45ad75117d852c5b0'
            'f750404931314dd20638998ca8f7bbc86e1e7c5033924392c4b62aeaab95109b')

_daemon="KaiT2en-Fedora-$_commit/t2-services/t2-touchid"
_shared="KaiT2en-Fedora-$_commit/t2-services/shared/integration"

_env() {
  CARGO_HOME="$srcdir/cargo-home" \
    RUSTFLAGS="$RUSTFLAGS --remap-path-prefix=$srcdir=/build" "$@"
}

prepare() {
  _env cargo fetch --locked --manifest-path "$_daemon/Cargo.toml" --target "$(rustc --print host-tuple)"
}

build() {
  _env make -C "$_daemon" build CARGO_FLAGS=--frozen
}

check() {
  _env make -C "$_daemon" test CARGO_FLAGS='--frozen --release'
  bash t2-touchid-pam-test t2-touchid-pam
}

package() {
  make -C "$_daemon" install PREFIX=/usr DESTDIR="$pkgdir"

  # Upstream numbers this 90-, but udev expands $name when the rule is read
  # and chwd renames the interface in 99-network-t2-ncm.rules: sort after it.
  install -Dm644 "$_shared/udev/90-t2-services-ncm.rules" \
    "$pkgdir/usr/lib/udev/rules.d/99-t2-services-ncm.rules"
  install -Dm644 "$_shared/NetworkManager/10-t2-services.conf" \
    "$pkgdir/usr/lib/NetworkManager/conf.d/10-t2-services.conf"

  install -Dm755 t2-touchid-pam "$pkgdir/usr/bin/t2-touchid-pam"
  install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
