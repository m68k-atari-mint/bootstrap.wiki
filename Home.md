This wiki aims to explain the goals behind this initiative / project.

# Motivation

Why another package manager? Isn't [SpareMiNT](https://freemint.github.io/sparemint/sparemint/) enough? What about [Gentoo](http://mikro.atari.org/gentoo.atariforge.org/)? [RPMint](http://rpmint.com/)? Let's take a look.

## opkg

The fact we are using [opkg](https://en.wikipedia.org/wiki/Opkg) is not based on personal preferences or dislikes against the others. The most important reasons why it was chosen are:
* it's lightweight, runnable even on unexpanded Atari machines
* bintray directly [supports it](https://www.jfrog.com/confluence/display/BT/Opkg+Repositories) so there is no server setup needed (YUM/.rpm and APT/.deb would be other alternatives)
* there is very little needed to actually create an opkg package file (compare to .deb or .rpm creation process)
* there is a GEM application available for installing packages

## SpareMiNT

SpareMiNT used to be _the_ FreeMiNT distribution back in the 90s / 00s. It spawned other nice projects like KGMD/KEMD or [EasyMiNT](https://atari.grossmaggul.de/). Its choice of package manager was based on Red Hat's then flagship - [Red Hat Linux](https://en.wikipedia.org/wiki/Red_Hat_Linux). So as long as the package was available in RH Linux, we could more or less painlessly have it as SpareMiNT package. Especially thanks to EasyMiNT many people could enter the world of FreeMiNT for the first time, try to compile their first program in C/C++, play in bash and so on. And of course - easily install other packages from the SpareMiNT archive.

# Goals
# Features

