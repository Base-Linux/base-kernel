# Maintainer: breakc (BreakCompiler) <comp@base-os.vercel.app>

: "${_BASE_ARCH:=v3}"
: "${_cachy_config:=yes}"
: "${_cpusched:=bore}"
: "${_makenconfig:=no}"
: "${_makexconfig:=no}"
: "${_localmodcfg:=no}"
: "${_use_current:=no}"
: "${_cc_harder:=yes}"
: "${_per_gov:=no}"
: "${_tcp_bbr3:=yes}"
: "${_HZ_ticks:=1000}"
: "${_tickrate:=full}"
: "${_preempt:=full}"
: "${_hugepage:=always}"
: "${_processor_opt:=generic_v${_BASE_ARCH#v}}"
: "${_use_llvm_lto:=thin}"
: "${_use_kcfi:=no}"
: "${_build_zfs:=no}"
: "${_build_nvidia_open:=no}"
: "${_build_nvidia_580xx:=no}"
: "${_build_r8125:=no}"
: "${_build_debug:=no}"

_is_lto_kernel() {
    [[ "$_use_llvm_lto" == "thin" || "$_use_llvm_lto" == "full" || "$_use_llvm_lto" == "thin-dist" ]]
}

_pkgsuffix=base
pkgbase="linux-$_pkgsuffix"
_major=7.3
_minor=8
pkgver="${_major}.${_minor}"
_tagrel=1
pkgrel=1
_srcname="cachyos-${_major}.${_minor}-${_tagrel}"
pkgdesc="Linux BORE + Clang ThinLTO + BBRv3 + 1000Hz Base OS Kernel [x86-64-${_BASE_ARCH}]"
arch=('x86_64')
url="https://vercel.app"
license=('GPL-2.0-only')
options=('!strip' '!debug' '!lto')
makedepends=(
    bc binutils cpio git glibc libelf libgcc openssl pahole perl python
    rust rust-bindgen rust-src tar xxhash xz zlib zstd
    clang llvm lld
)

source=(
    "https://github.com/CachyOS/linux/releases/download/${_srcname}/${_srcname}.tar.gz"
)
sha256sums=('SKIP')

BUILD_FLAGS=(
    CC=clang
    LD=ld.lld
    LLVM=1
    LLVM_IAS=1
)

export KBUILD_BUILD_HOST=base-os
export KBUILD_BUILD_USER="$pkgbase"
export KBUILD_BUILD_TIMESTAMP="$(date -Ru${SOURCE_DATE_EPOCH:+d @$SOURCE_DATE_EPOCH})"

_die() { error "$@"; exit 1; }

_fetch_cachy_extras() {
    local fetch_dir="$srcdir/_cachy_fetch"
    local cfg_repo="https://github.com/CachyOS/linux-cachyos.git"
    local patch_repo="https://github.com/CachyOS/kernel-patches.git"

    rm -rf "$fetch_dir"
    mkdir -p "$fetch_dir"

    echo "Fetching CachyOS config..."
    git clone --depth 1 --filter=blob:none --sparse "$cfg_repo" "$fetch_dir/linux-cachyos"
    git -C "$fetch_dir/linux-cachyos" sparse-checkout set --no-cone "linux-cachyos/config"

    echo "Fetching CachyOS patches for ${_major}..."
    git clone --depth 1 --filter=blob:none --sparse "$patch_repo" "$fetch_dir/kernel-patches"
    git -C "$fetch_dir/kernel-patches" sparse-checkout set --no-cone \
        "${_major}/misc/dkms-clang.patch" \
        "${_major}/sched/0001-bore-cachy.patch"

    cp "$fetch_dir/linux-cachyos/linux-cachyos/config" "$srcdir/config"
    cp "$fetch_dir/kernel-patches/${_major}/misc/dkms-clang.patch" "$srcdir/dkms-clang.patch"
    cp "$fetch_dir/kernel-patches/${_major}/sched/0001-bore-cachy.patch" "$srcdir/0001-bore-cachy.patch"
}

prepare() {
    _fetch_cachy_extras

    cd "$srcdir/$_srcname"

    echo "-$pkgrel" > localversion.10-pkgrel
    echo "-$_pkgsuffix" > localversion.20-pkgname

    local patch_file
    for patch_file in dkms-clang.patch 0001-bore-cachy.patch; do
        echo "Applying patch $patch_file..."
        patch -Np1 < "$srcdir/$patch_file"
    done

    cp "$srcdir/config" .config

    local march="${_processor_opt^^}"
    case "$march" in
        GENERIC_V[1-4])
            scripts/config -e GENERIC_CPU -d MZEN4 -d X86_NATIVE_CPU \
                --set-val X86_64_VERSION "${march#GENERIC_V}"
            ;;
        ZEN4)
            scripts/config -d GENERIC_CPU -e MZEN4 -d X86_NATIVE_CPU
            ;;
        NATIVE)
            scripts/config -d GENERIC_CPU -d MZEN4 -e X86_NATIVE_CPU
            ;;
    esac

    scripts/config -e CACHY
    scripts/config -e SCHED_BORE
    scripts/config -e LTO_CLANG_THIN
    scripts/config -d HZ_300 -e "HZ_${_HZ_ticks}" --set-val HZ "${_HZ_ticks}"
    scripts/config -d HZ_PERIODIC -d NO_HZ_IDLE -d CONTEXT_TRACKING_FORCE \
        -e NO_HZ_FULL_NODEF -e NO_HZ_FULL -e NO_HZ -e NO_HZ_COMMON -e CONTEXT_TRACKING
    scripts/config -e PREEMPT -d PREEMPT_LAZY
    scripts/config -d CC_OPTIMIZE_FOR_PERFORMANCE -e CC_OPTIMIZE_FOR_PERFORMANCE_O3
    scripts/config -d TRANSPARENT_HUGEPAGE_MADVISE -e TRANSPARENT_HUGEPAGE_ALWAYS

    # TCP BBRv3 ve FQ ayarları
    scripts/config -m TCP_CONG_CUBIC -d DEFAULT_CUBIC \
        -e TCP_CONG_BBR -e DEFAULT_BBR \
        --set-str DEFAULT_TCP_CONG bbr \
        -m NET_SCH_FQ_CODEL -e NET_SCH_FQ \
        -d DEFAULT_FQ_CODEL -e DEFAULT_FQ

    # 100 MB siniri ve derleme hizi icin gereksiz debug/eski suruculeri kapat
    scripts/config -d DEBUG_KERNEL -d DEBUG_INFO -d DEBUG_INFO_BTF -d DEBUG_INFO_REDUCED
    scripts/config -d INFINIBAND -d ISDN -d HAMRADIO -d COMEDI

    make "${BUILD_FLAGS[@]}" prepare
    yes "" | make "${BUILD_FLAGS[@]}" olddefconfig >/dev/null
    make -s kernelrelease > version
    echo "Prepared $pkgbase version $(<version)"
}

build() {
    cd "$srcdir/$_srcname"
    make "${BUILD_FLAGS[@]}" -j"$(nproc)" all
}

_package() {
    pkgdesc="The $pkgdesc"
    depends=('coreutils' 'kmod' 'initramfs')
    optdepends=(
        'wireless-regdb: to set the correct wireless channels of your country'
        'linux-firmware: firmware images needed for some devices'
        'scx-scheds: to use sched-ext schedulers'
    )
    provides=(
        'linux' 'VIRTUALBOX-GUEST-MODULES' 'WIREGUARD-MODULE'
        'KSMBD-MODULE' 'V4L2LOOPBACK-MODULE' 'NTSYNC-MODULE'
        'VHBA-MODULE' 'ADIOS-MODULE'
    )

    cd "$srcdir/$_srcname"
    local modulesdir="$pkgdir/usr/lib/modules/$(<version)"

    install -Dm644 "$(make -s image_name)" "$modulesdir/vmlinuz"
    echo "$pkgbase" | install -Dm644 /dev/stdin "$modulesdir/pkgbase"

    ZSTD_CLEVEL=19 make "${BUILD_FLAGS[@]}" INSTALL_MOD_PATH="$pkgdir/usr" INSTALL_MOD_STRIP=1 \
        DEPMOD=/doesnt/exist modules_install

    rm -f "$modulesdir"/build
}

_package-headers() {
    pkgdesc="Headers and scripts for building modules for the $pkgdesc"
    depends=(binutils glibc libelf libgcc openssl pahole xxhash zlib zstd "${pkgbase}" clang llvm lld)
    provides=('linux-headers' 'LINUX-HEADERS')

    cd "$srcdir/$_srcname"
    local builddir="$pkgdir/usr/lib/modules/$(<version)/build"

    install -Dt "$builddir" -m644 .config Makefile Module.symvers System.map localversion.* version vmlinux
    install -Dt "$builddir/kernel" -m644 kernel/Makefile
    install -Dt "$builddir/arch/x86" -m644 arch/x86/Makefile
    cp -t "$builddir" -a scripts
    ln -srt "$builddir" "$builddir/scripts/gdb/vmlinux-gdb.py"

    install -Dt "$builddir/tools/objtool" tools/objtool/objtool
    if [ -f tools/bpf/resolve_btfids/resolve_btfids ]; then
        install -Dt "$builddir/tools/bpf/resolve_btfids" tools/bpf/resolve_btfids/resolve_btfids
    fi

    cp -t "$builddir" -a include
    cp -t "$builddir/arch/x86" -a arch/x86/include
    install -Dt "$builddir/arch/x86/kernel" -m644 arch/x86/kernel/asm-offsets.s

    find . -name 'Kconfig*' -exec install -Dm644 {} "$builddir/{}" \;
    make INSTALL_MOD_PATH="$pkgdir/usr" vdso_install link=

    for arch in "$builddir"/arch/*/; do
        [[ "$arch" == */x86/ ]] && continue
        rm -r "$arch"
    done

    rm -rf "$builddir/Documentation"
    find -L "$builddir" -type l -delete
    find "$builddir" -type f -name '*.o' -delete
    strip -v ${STRIP_STATIC:-} "$builddir/vmlinux"

    mkdir -p "$pkgdir/usr/src"
    ln -sr "$builddir" "$pkgdir/usr/src/$pkgbase"
}

pkgname=("$pkgbase" "$pkgbase-headers")
for _p in "${pkgname[@]}"; do
    eval "package_${_p}() {
        $(declare -f "_package${_p#$pkgbase}")
        _package${_p#$pkgbase}
    }"
done
