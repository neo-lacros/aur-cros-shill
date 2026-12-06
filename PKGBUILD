# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-shill
pkgver=0.1
pkgrel=2
pkgdesc='Network connection manager for ChromiumOS'
arch=('x86_64')
url='https://chromium.googlesource.com/chromiumos/platform2/+/HEAD/shill'
license=('BSD-3-Clause')
provides=('cros-dbus-provider-network')
conflicts=('cros-shim-networkmanager')
optdepends=('cros-fdo-bridge-shill: expose org.freedesktop.NetworkManager to Linux apps')
depends=(
  'c-ares'
  'cros-bootstat'
  'cros-chaps'
  'cros-config'
  'cros-dbus-client-headers'
  'cros-libbrillo'
  'cros-libchrome'
  'cros-libnet-base'
  'cros-libpasswordprovider'
  'cros-metrics'
  'cros-minijail'
  'cros-mojo-service-manager'
  'cros-patchpanel-client'
  'cros-system-api'
  'cros-vboot-reference'
  'dbus'
  'dhcpcd'
  'glibc'
  'libnl'
  'modemmanager'
  'openssl'
  're2'
  'systemd-libs'
  'wpa_supplicant'
)
makedepends=(
  'clang'
  'compiler-rt'
  'cros-bootstat'
  'cros-common-mk'
  'cros-dbus-bindings'
  'cros-dbus-client-headers'
  'cros-vboot-reference'
  'git'
  'gn'
  'lld'
  'llvm'
  'ninja'
  'pkgconf'
  'ppp'
  'python'
  'util-linux-libs'
)
options=('!lto')

_local_src_dir=""

_resolve_local_src() {
  _local_src_dir=""
  if [[ -n "${CROS_LOCAL_SRC:-}" ]]; then
    if [[ -d "${CROS_LOCAL_SRC}/tree/src/platform2/shill" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/tree/src/platform2"
    elif [[ -d "${CROS_LOCAL_SRC}/src/platform2/shill" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/src/platform2"
    elif [[ -d "${CROS_LOCAL_SRC}/platform2/shill" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/platform2"
    elif [[ -d "${CROS_LOCAL_SRC}/shill" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}"
    fi
  fi
}

_resolve_local_src
if [[ -n "${_local_src_dir}" ]]; then
  source=(
    '0001-disable-gnu-variable-sized-type-warning.patch'
    '0002-fix-mm1-dbus-proxy-object-path.patch'
    '0003-disable-precompiled-headers.patch'
    '0004-modern-pppd-cplusplus-compat.patch'
    '0005-pkcs11-util-climits.patch'
    '0006-wifi-rf-cstdint.patch'
    '0007-always-build-vpn-util.patch'
    'cros-shill.service'
    'LICENSE'
    'mm1-org.freedesktop.ModemManager1.Modem.Location.xml'
    'mm1-org.freedesktop.ModemManager1.Modem.Modem3gpp.ProfileManager.xml'
    'mm1-org.freedesktop.ModemManager1.Modem.Modem3gpp.xml'
    'mm1-org.freedesktop.ModemManager1.Modem.ModemCdma.xml'
    'mm1-org.freedesktop.ModemManager1.Modem.Signal.xml'
    'mm1-org.freedesktop.ModemManager1.Modem.Simple.xml'
    'mm1-org.freedesktop.ModemManager1.Modem.xml'
    'mm1-org.freedesktop.ModemManager1.Sim.xml'
    'mm1-org.freedesktop.ModemManager1.xml'
  )
  sha256sums=(
    'bf915c52a0bc9756dc840f81bf255995bdd711222d52fa0045ebb0d472a3189e'
    '395d849187d8ae0c9b3e80a79fa5c5e3d0e338b2f8ddbfb3858f6ebeeb0ec31d'
    '078f3133f97c0e7abb65e30deb0dc199c1745b6807719af345ce7826b1856aa9'
    'cc48a217b9de9f45f749da644e8ed8ba52ac18a24eae245927edc23ae3499b88'
    '86dbf76f4dd2ff79ccef8a43bd3f67da5d1807d979a0c5e04f4ca3fdfe5a5938'
    '3f00fec0d6987c8271d572ccb2cec144a458b1e0c7dc023148ae5c095fdfec31'
    'e092232bfd1fe006cb8f15c7ee0bf071bd97a9cb6bb627ef9b53ce3f2c55516b'
    'bc416d52499a13657d520dfd372ebeb015a47194f0d6b5a3f878febe2dcbbc38'
    'd20e000b94db73939f262badd4994a6451c7f61ddd192e13c90f48399af2c9c6'
    '77b3bf4178964ed7205c9788b7f42065ea4b203d705f81de8bf119b80e627146'
    'a73ee82bbbfdbdc826d8784f8f140a80bcfba37e5f25b013408045886069ff35'
    'c6e96269492e8fb1ac5110200b4003b2932d4cff192c5e27155f4e1d60a558db'
    '67f55d6ffafae92887f01d9cd22e7842b63a9e5c2f4d45a1f118e8a4509f4cbd'
    '908b6641f94828440e1dd3e821636be3dbc0f8f044388d6f9021ac373d83bcc5'
    '5f3ef18a65556325a08a1c45af1fdc2d4cd2fc87036cfd381cd876bc9a389f1d'
    '9afc9c293ce2fa2ac8c5c49a53e6403ee2d4efcb6931e753896ee4b278e60982'
    '4d0ee9f5a5e184aa3497063f198024d49d3131ebd04d320c726555e7b0b07546'
    'd06a39bd4834ff8244fdd2f6a3333203bd8a82549fd17ac4cfa4e2ec27fcf714'
  )
else
  source=(
    "platform2::git+https://chromium.googlesource.com/chromiumos/platform2.git#branch=main"
    '0001-disable-gnu-variable-sized-type-warning.patch'
    '0002-fix-mm1-dbus-proxy-object-path.patch'
    '0003-disable-precompiled-headers.patch'
    '0004-modern-pppd-cplusplus-compat.patch'
    '0005-pkcs11-util-climits.patch'
    '0006-wifi-rf-cstdint.patch'
    '0007-always-build-vpn-util.patch'
    'cros-shill.service'
    'LICENSE'
    'mm1-org.freedesktop.ModemManager1.Modem.Location.xml'
    'mm1-org.freedesktop.ModemManager1.Modem.Modem3gpp.ProfileManager.xml'
    'mm1-org.freedesktop.ModemManager1.Modem.Modem3gpp.xml'
    'mm1-org.freedesktop.ModemManager1.Modem.ModemCdma.xml'
    'mm1-org.freedesktop.ModemManager1.Modem.Signal.xml'
    'mm1-org.freedesktop.ModemManager1.Modem.Simple.xml'
    'mm1-org.freedesktop.ModemManager1.Modem.xml'
    'mm1-org.freedesktop.ModemManager1.Sim.xml'
    'mm1-org.freedesktop.ModemManager1.xml'
  )
  sha256sums=(
    'SKIP'
    'bf915c52a0bc9756dc840f81bf255995bdd711222d52fa0045ebb0d472a3189e'
    '395d849187d8ae0c9b3e80a79fa5c5e3d0e338b2f8ddbfb3858f6ebeeb0ec31d'
    '078f3133f97c0e7abb65e30deb0dc199c1745b6807719af345ce7826b1856aa9'
    'cc48a217b9de9f45f749da644e8ed8ba52ac18a24eae245927edc23ae3499b88'
    '86dbf76f4dd2ff79ccef8a43bd3f67da5d1807d979a0c5e04f4ca3fdfe5a5938'
    '3f00fec0d6987c8271d572ccb2cec144a458b1e0c7dc023148ae5c095fdfec31'
    'e092232bfd1fe006cb8f15c7ee0bf071bd97a9cb6bb627ef9b53ce3f2c55516b'
    'bc416d52499a13657d520dfd372ebeb015a47194f0d6b5a3f878febe2dcbbc38'
    'd20e000b94db73939f262badd4994a6451c7f61ddd192e13c90f48399af2c9c6'
    '77b3bf4178964ed7205c9788b7f42065ea4b203d705f81de8bf119b80e627146'
    'a73ee82bbbfdbdc826d8784f8f140a80bcfba37e5f25b013408045886069ff35'
    'c6e96269492e8fb1ac5110200b4003b2932d4cff192c5e27155f4e1d60a558db'
    '67f55d6ffafae92887f01d9cd22e7842b63a9e5c2f4d45a1f118e8a4509f4cbd'
    '908b6641f94828440e1dd3e821636be3dbc0f8f044388d6f9021ac373d83bcc5'
    '5f3ef18a65556325a08a1c45af1fdc2d4cd2fc87036cfd381cd876bc9a389f1d'
    '9afc9c293ce2fa2ac8c5c49a53e6403ee2d4efcb6931e753896ee4b278e60982'
    '4d0ee9f5a5e184aa3497063f198024d49d3131ebd04d320c726555e7b0b07546'
    'd06a39bd4834ff8244fdd2f6a3333203bd8a82549fd17ac4cfa4e2ec27fcf714'
  )
fi

prepare() {
  local src_dir="${srcdir}/platform2"

  _resolve_local_src
  if [[ -n "${_local_src_dir}" ]]; then
    src_dir="${_local_src_dir}"
  fi

  rm -rf "${srcdir}/work" "${srcdir}/out"
  mkdir -p "${srcdir}/work" "${srcdir}/out"

  install -Dm644 "${src_dir}/LICENSE" "${srcdir}/work/LICENSE"
  tar -C "${src_dir}" \
    --exclude='./.git' \
    --exclude='__pycache__' \
    --exclude='*.pyc' \
    -cf - shill | tar -C "${srcdir}/work" -xf -

  mkdir -p "${srcdir}/work/shill/dbus_bindings/mm1"
  for _xml in "${srcdir}"/mm1-*.xml; do
    cp "${_xml}" "${srcdir}/work/shill/dbus_bindings/mm1/${_xml##*/mm1-}"
  done

  patch -d "${srcdir}/work" -Np1 -i "${srcdir}/0001-disable-gnu-variable-sized-type-warning.patch"
  patch -d "${srcdir}/work" -Np1 -i "${srcdir}/0002-fix-mm1-dbus-proxy-object-path.patch"
  patch -d "${srcdir}/work" -Np1 -i "${srcdir}/0003-disable-precompiled-headers.patch"
  patch -d "${srcdir}/work" -Np1 -i "${srcdir}/0004-modern-pppd-cplusplus-compat.patch"
  patch -d "${srcdir}/work" -Np1 -i "${srcdir}/0005-pkcs11-util-climits.patch"
  patch -d "${srcdir}/work" -Np1 -i "${srcdir}/0006-wifi-rf-cstdint.patch"
  patch -d "${srcdir}/work" -Np1 -i "${srcdir}/0007-always-build-vpn-util.patch"
}

build() {
  export CC=clang
  export CXX=clang++
  export AR=llvm-ar
  export PKG_CONFIG_IGNORE_CONFLICTS=1
  # libc++ no longer includes <cstring>/<cstdint> transitively.
  export CXXFLAGS="${CXXFLAGS:-} -include cstring -include cstdint"
  # cros-dbus-client-headers' libpatchpanel-client.pc omits -lpatchpanel-client.
  export LDFLAGS="${LDFLAGS:-} -lpatchpanel-client"

  platform2-arch-build \
    --pkg shill \
    --src "${srcdir}/work/shill" \
    --out "${srcdir}/out" \
    --libdir /usr/lib \
    --action configure

  mkdir -p "${srcdir}/out/out/Default/obj/shill"/{cellular,dbus,ethernet,mojom,network,store,supplicant,upstart,vpn,wifi,pch}

  platform2-arch-build \
    --pkg shill \
    --src "${srcdir}/work/shill" \
    --out "${srcdir}/out" \
    --libdir /usr/lib \
    --action compile

  platform2-arch-build \
    --pkg shill \
    --src "${srcdir}/work/shill" \
    --out "${srcdir}/out" \
    --libdir /usr/lib \
    --action install > "${srcdir}/install.cmds"
}

package() {
  cros-install-to-pkgdir --pkgdir "${pkgdir}" --usr-merge "${srcdir}/install.cmds"
  install -Dm755 "${srcdir}/out/out/Default/shill" "${pkgdir}/usr/bin/shill"
  rm -rf "${pkgdir}/etc/init"
  install -Dm644 "${srcdir}/work/shill/shims/org.chromium.flimflam.conf" "${pkgdir}/etc/dbus-1/system.d/org.chromium.flimflam.conf"
  install -Dm644 "${srcdir}/cros-shill.service" "${pkgdir}/usr/lib/systemd/system/cros-shill.service"
  install -Dm644 "${srcdir}/work/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
