# Written offer of source

Some of the software in the tool packs is free software under the GNU General Public License (GPL), the GNU Lesser General Public License (LGPL), the
Mozilla Public License or similar terms that give you the right to the complete corresponding source code. This is the offer of it.

**What you can have:** for any package listed in `sources-<pack>.tsv` that came with the pack you hold, the source package it was built from, at the
version listed, and for the programs named in `NOTICE-<pack>.md` as free software (their upstream source and version are named there) the source of
that version.

**How:** the sources of the Debian and Ubuntu packages are public and keep their old versions:

- Debian: https://snapshot.debian.org/ (search by source package and version), or `apt-get source <source package>=<version>` against a Debian
  source repository.
- Ubuntu: https://launchpad.net/ubuntu/+source/<source package>/<version>, or `apt-get source`.
- The other programs: the address given in `NOTICE-<pack>.md`, at the tag or commit given there.

If you cannot get something from those places, ask for it by opening an issue at https://github.com/Collectively-Gary/garyos-packs/issues naming the
pack file and the package. It will be sent to you, for no more than the cost of doing so.

**How long:** this offer is open to anyone who holds the pack, for at least three years after the release that carries it and for as long as that
release is offered for download.

No part of GaryOS itself is covered by this offer: the packs hold separate programs that GaryOS starts and talks to through a socket. They are not
linked with GaryOS.
