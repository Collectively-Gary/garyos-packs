# GaryOS tool packs

Archives of the tool images that GaryOS runs on a person's own machine (reading and covering faces and personal data in pictures and documents,
the Evidence Kit, reading text aloud, a sandbox for analysis, a browser). They are published here as release files so the app can fetch them over
the connection its user chose, instead of pulling from an image registry, which would show the user's address to whoever serves the image.

**You do not need anything in this repository to use GaryOS.** The app lists the packs it can use, and fetches or loads the ones a person adds.

## What a release holds

- `garyos-pack-<name>-<version>.tar.xz`: the images of one pack, saved together with `docker save` and compressed with xz. An archive over 1.9 GB is
  cut into numbered pieces, `<archive>.001`, `.002` and so on, which the app joins.
- `SHA256SUMS`: the sha256 of every file above.
- `NOTICE.md`: the licences of what is inside.

The files are checked by the app, not by trust in this page: GaryOS ships with the size and sha256 of every file (and of every piece), refuses and
deletes anything else, and checks that each image has the id it expects after loading.

## Loading by hand

Put the files of one pack in one folder (every piece, if it is in pieces) and `docker load` the archive, or add the folder in the app's pack
screen. To check a file yourself: `sha256sum -c SHA256SUMS --ignore-missing`.

## Nothing else is here

No source code, no keys, no personal data. Source for the free software inside is named in `NOTICE.md`.
