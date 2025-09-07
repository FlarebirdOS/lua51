pkgname=lua51
pkgver=5.1.5
pkgrel=1
pkgdesc="Powerful lightweight programming language designed for extending applications"
arch=('x86_64')
url="https://www.lua.org"
license=('MIT')
depends=('readline')
source=(https://www.lua.org/ftp/lua-${pkgver}.tar.gz
    lua-5.1.5-shared_library-1.patch)
sha256sums=(2640fc56a795f29d28ef15e13c34a47e223960b0240e8cb0a82d9b0738695333
    5a35b743139bc455d8080651768842bf6c5093d6f6e8e7afe936d59f4169e64d)

prepare() {
    cd lua-${pkgver}

    patch -Np1 -i ${srcdir}/lua-5.1.5-shared_library-1.patch

    sed -e 's:llua:llua5.1:'             \
        -e 's:/include:/include/lua5.1:' \
        -i etc/lua.pc

    sed -r -e '/^LUA_(SO|A|T)=/ s/lua/lua5.1/' \
           -e '/^LUAC_T=/ s/luac/luac5.1/'     \
           -i src/Makefile

    sed -i '/#define LUA_ROOT/s:/usr/local/:/usr/:' src/luaconf.h
}

build() {
    cd lua-${pkgver}

    make CC="${CHOST}-gcc" MYCFLAGS="${CFLAGS} -fPIC" MYLDFLAGS="${LDFLAGS}" linux
}

package() {
    cd lua-${pkgver}

    make TO_BIN='lua5.1 luac5.1'                     \
         TO_LIB="liblua5.1.so liblua5.1.so.5.1 liblua5.1.so.${pkgver}" \
         INSTALL_DATA="cp -d"                        \
         INSTALL_TOP=${pkgdir}/usr                   \
         INSTALL_LIB=${pkgdir}/usr/lib64             \
         INSTALL_CMOD=${pkgdir}/usr/lib64/lua/${pkgver%.*}  \
         INSTALL_INC=${pkgdir}/usr/include/lua5.1    \
         INSTALL_MAN=${pkgdir}/usr/share/man/man1    \
         install

    install -Dm644 etc/lua.pc ${pkgdir}/usr/lib64/pkgconfig/lua51.pc
    ln -sf lua51.pc ${pkgdir}/usr/lib64/pkgconfig/lua5.1.pc
    ln -sf lua51.pc ${pkgdir}/usr/lib64/pkgconfig/lua-5.1.pc

    install -d ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
    install -m644 doc/*.{gif,png,css,html} ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
    install -Dm644 COPYRIGHT ${pkgdir}/usr/share/licenses/${pkgname}-${pkgver}/COPYRIGHT

    ln -s liblua5.1.so ${pkgdir}/usr/lib64/liblua.so.5.1
    ln -s liblua5.1.so ${pkgdir}/usr/lib64/liblua.so.$pkgver

    mv ${pkgdir}/usr/share/man/man1/lua.1 ${pkgdir}/usr/share/man/man1/lua5.1.1
    mv ${pkgdir}/usr/share/man/man1/luac.1 ${pkgdir}/usr/share/man/man1/luac5.1.1

}
