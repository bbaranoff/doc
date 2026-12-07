# doc

The documentation of the bench and its exports.

A **logical module** of the GSM bench ([osmo-operator](https://github.com/bbaranoff/osmo-operator)), taken out of it for the
migration to independent modules ([osmo-ppa/operator-full/MIGRATION.md](https://github.com/bbaranoff/osmo-ppa/blob/main/operator-full/MIGRATION.md)).
One module per function of the bench; each configuration and each script lives in the module of its function.

Made of: Quarto, notebooks.

## Install

The package `osmo-banc-doc` puts this tree, as it is, into **`/opt/GSM/doc`** (the name of the module, as every
module of the bench: `/opt/GSM/operator`, `/opt/GSM/pbx`, ...).

```sh
sudo apt install -y dpkg-dev debhelper
make deb                       # dist/osmo-banc-doc_*.deb
sudo apt install ./dist/osmo-banc-doc_*.deb
```

From the [build](https://github.com/bbaranoff/build) module, for all the modules at once: `modules-install deb` (ready-made
packages) or `modules-install source` (clones each module and builds its package here, as the PPA would).

## State

**First step of the split: the files, as they are, and their package.** Copied unchanged from osmo-operator at
commit `ac030f6` (2026-12-04), at the same paths under the module. **Nothing is rewired yet**: the scripts still
expect the osmo-operator tree (`/opt/GSM/osmo-operator`, its `lib/`, its `configs/`); the package only declares
`bash` and `python3` as dependencies. osmo-operator itself is untouched and remains the reference until the
module runs from `/opt/GSM/doc` and is in `osmo-operator-full`.

To do: paths and dependencies on the other modules, real `Depends`, commands in `/usr/bin`, the PPA.

## Files (18)

| file | in osmo-operator |
|---|---|
| `LICENSE` | same path |
| `README.md` | same path |
| `doc/README-architecture.md` | same path |
| `doc/README-docs.md` | same path |
| `doc/images/constellation.png` | same path |
| `doc/images/osmo-iso-gtk.png` | same path |
| `doc/notes.md` | same path |
| `tools/dockerfile-to-install-md.sh` | same path |
| `tools/full_qmd.sh` | same path |
| `tools/full_text.sh` | same path |
| `tout-en-un.py` | same path |
| `wiki/Environnement.md` | same path |
| `wiki/Home.md` | same path |
| `wiki/README-notebook.md` | same path |
| `wiki/Reference.md` | same path |
| `wiki/Resultats.md` | same path |
| `wiki/exercices.ipynb` | same path |
| `wiki/plymouth-osmo-bts.gif` | same path |

## Licence

GNU GPL version 3 or later, as osmo-operator (`LICENSE`).
