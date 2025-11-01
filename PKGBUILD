pkgname=perl-pod-parser
pkgver=1.67
pkgrel=1
pkgdesc="Modules for parsing/translating POD format documents"
arch=('x86_64')
url="https://metacpan.org/release/Pod-Parser"
license=('GPL-1.0-or-later OR Artistic-1.0-Perl')
depends=('perl')
options=('!emptydirs')
source=(https://cpan.metacpan.org/authors/id/M/MA/MAREKR/Pod-Parser-${pkgver}.tar.gz)
sha256sums=(5deccbf55d750ce65588cd211c1a03fa1ef3aaa15d1ac2b8d85383a42c1427ea)

build() {
    cd Pod-Parser-${pkgver}

    perl Makefile.PL

    make
}

package() {
    cd Pod-Parser-${pkgver}

    make DESTDIR=${pkgdir} install
}
