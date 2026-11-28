# Notice

The packs hold software under several licences, mostly free software. Each release carries, for every pack in it:

- `NOTICE-<pack>.md`: what is inside that pack, under what licence, and where the source of each free-software part is (address, tag or commit);
- `sources-<pack>.tsv`: every package in the pack's images, each Debian or Ubuntu package with the source package and version it was built from;
- `SOURCE-OFFER.md`: how to get the source of any of it.

The full text of every licence is inside the image it belongs to (`/usr/share/doc/<package>/copyright` and `/licenses`).

A pack is released only after its licences have been looked at. A pack with no `NOTICE-<pack>.md` in a release has not been released.

The images are separate programs that GaryOS starts in sealed containers and talks to over a socket. No GaryOS code is linked into them.
