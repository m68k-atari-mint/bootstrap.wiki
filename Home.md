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

SpareMiNT used to be _the_ FreeMiNT distribution back in the 90s / 00s. It spawned other nice projects like KGMD/KEMD or [EasyMiNT](https://atari.grossmaggul.de/). Its choice of package manager was based on Red Hat's then flagship - [Red Hat Linux](https://en.wikipedia.org/wiki/Red_Hat_Linux). So as long as the package was available in RH Linux, we could more or less painlessly have it as a SpareMiNT package. Especially thanks to EasyMiNT many people could enter the world of FreeMiNT for the first time, try to compile their first program in C/C++, play in bash and so on. And of course - easily install other packages from the SpareMiNT archive.

But that was a long time ago. Nearly all packages had their last update in 2000, compiled against gcc 2.95. So nowadays, if you want to have up-to-date packages, you need to start basically from scratch, nearly nothing is reusable from the SpareMiNT packages -- most of them do not compile anymore (due to stricter compiler), some even do not exist anymore (because they split/merged into other packages) and so on.

## Gentoo

Gentoo was Alan Hourihane's ambitious project. He took a different approach, he tried to include all FreeMiNT-specific changes into a mainstream distribution and go from there. To a large extent he had succeeded, during [six years](https://bugs.gentoo.org/buglist.cgi?bug_file_loc_type=allwordssubstr&bug_status=NEW&bug_status=ASSIGNED&bug_status=REOPENED&bug_status=RESOLVED&bugidtype=include&chfieldto=Now&cmdtype=doit&email1=prefix&email2=alanh&emailassigned_to1=1&emailassigned_to2=1&emailcc2=1&emailreporter2=1&emailtype1=substring&emailtype2=substring&field0-0-0=noop&keywords_type=allwords&long_desc_type=substring&order=Reuse%20same%20sort%20as%20last%20time&query_format=advanced&short_desc_type=allwordssubstr&status_whiteboard_type=allwordssubstr&type0-0-0=noop) he had contributed to not only Gentoo patches but many times directly to upstream, so everyone downloading the latest source code could benefit from his work.

Many FreeMiNT patches however hadn't been ever published so most of the binary content we still have available for download/use comes without any source code.

## RPMint

RPMint is Mark Duckworth's latest attempt to provide a complex and full featured build farm. More or less based on SpareMiNT's roots. You can read about his progress [here](https://www.atari-source.org). I'm sure this will take a while until we see the light of day so until then -- we'll do our best with our humble opkg.

# Goals

The previous section could make you feel this is all about having a package manager, as a replacement for SpareMiNT. This is far from true, actually using the opkg (or anything else) is just a necessity we can't avoid. So what do we want to achieve here? Let's list the most annoying issues with Atari/FreeMiNT developemnt:
* **Non-deterministic build environment:** you never know for sure how given software (be it a port, package or just some random tool from Linux world) was built. Was it for 68000? If for 68020-60, did the author have also other 68020-60 libraries with it? What build flags did he use? In what versions those libraries were?
* **Source code availability/quality:** sometimes the author puts it on his website, sometimes attaches it to the binary release, sometimes you have to ask him. In general, you never really know what you get. Many times it contains custom paths, references oddly named tools etc.
* **Support for multiple targets:** most importantly, this is related to [FireBee](http://firebee.org/) builds. Many times the author doesn't know how to compile for this machine or he does know but is unwilling to have ColdFire libraries installed etc. Same goes for 68020-60 builds, sometimes they run faster or are smaller and yet you have to compile them by yourself.
* **Inability to easily update:** for instance, if a bug is discovered in mintlib or SDL, it would be super nice to have the possibility to update all applications without much hassle.
* **Dependency tracking:** this is related to the previous paragraph, it would be helpful to be able to determine which packages have to be recompiled in case some of their prerequisites change.
* **Prerequisites availability:** the FreeMiNT project [offers](https://freemint.github.io/#snapshots) the basic libraries to start any C/C++ development. However what about the rest? There have been numerous "software repositories" available but they all more or less suffer from the issues above:
    * Vincent Rivière's [cross-tools](http://vincent.riviere.free.fr/soft/m68k-atari-mint/) and [archive](http://vincent.riviere.free.fr/soft/m68k-atari-mint/archives/mint/)
    * Thorsten Otto's [cross-tools and archive](http://www.tho-otto.de/crossmint.php)
    * Patrice Mandin's [ports](http://pmandin.atari.org)
    * Keith Scroggins's [work](http://atarimint.blogspot.com/) and [archive](https://web.archive.org/web/20100112115937/http://www.radix.net/~atari/) (raw and richer version [here](https://web.archive.org/web/20100524152011/http://www.radix.net/~atari/mint))
* **Subtle bugs introduced by cross-compiling:** cross-compiling not only suffers from all points above but also introduces another issue: `./configure` process is not always bullet-proof. So it often just guesses the right answer. Or uses the build system's value. All seems fine until the final executable is run on real hardware and then odd things can be observed.

This project's aim is to solve all of the issues to some extent.

# Features

