# lab-sync

Pulls the current film-stock catalogue from the
[Spektrafilm Pack Creator](https://piratenpanda.github.io/spektrafilm-stock-repo/#install)
and installs the pack it builds, so darktable's spektrafilm module gets new stocks
without the browser download/unzip/`darktablerc` dance.

## Usage

```sh
./lab-sync.ts              # install the full catalogue (darktable's stocks + all added ones)
./lab-sync.ts --dry-run    # show the pack hash and paths, change nothing
./lab-sync.ts --stocks kodak_portra_400,cinestill_800t   # a subset; papers are added for you
```

Then restart darktable. It is idempotent: a second run costs one catalogue request
and prints `up to date`.

The script is TypeScript run straight by Node — no build step, no `package.json`,
no dependencies. Node strips the types (>= 22.18 / 23.6, tested on 26.13); relative
`.ts` imports must spell the extension out.

Options:

| flag | meaning |
| --- | --- |
| `--stocks a,b,c` | install only these stocks; papers the selected films print on are added automatically |
| `--dry-run` | report the hash and target paths, write nothing |
| `--force` | edit `darktablerc` even while darktable is running |
| `--packs DIR` | pack folder, default `~/.local/share/darktable/spektrafilm/packs` |
| `--rc FILE` | config file, default `~/.config/darktable/darktablerc` |
| `--base URL` | site root, default `https://piratenpanda.github.io/spektrafilm-stock-repo` |

## What it does

1. Fetches `data/catalog.json` from the site.
2. Computes the pack's identity with the same FNV-1a recipe the page uses, so the
   folder name matches what darktable checks against `pack.json`.
3. Downloads `pack/pack.json`, both spectral upsampling tables and every selected
   profile, verifies each against the catalogue's sha256, and patches `pack.json`
   exactly as the page's `Download pack` does (tables declared, own `pack_hash`).
4. Stages into `packs/.lab-sync-*` and renames into `packs/<hash>/`, so an
   interrupted run never leaves a half-written pack.
5. Writes `plugins/darkroom/spektrafilm/default_pack=<hash>` into `darktablerc`,
   leaving the rest of the file byte-for-byte alone. It refuses to do this while
   darktable is running unless `--force` is given, because darktable rewrites
   `darktablerc` on exit and would drop the line.
6. Reports which stocks are new, changed or dropped compared with the pack it
   replaced (the one `darktablerc` named, else the newest other pack folder).

## Things to know

- One pack is used for new edits at a time; it replaces darktable's own stocks
  for new edits rather than adding to them. Old edits keep rendering with the
  pack they recorded, so old pack folders under `packs/` are never removed by
  this tool — delete them by hand when you are sure no edit uses them.
- Pack format 3 (and the `default_pack` line) needs darktable 5.8 or a master
  build that carries PR #23236. On older builds the new pack is still picked up
  as the newest folder in `packs/`, and the `default_pack` line is inert until
  you upgrade — but darktable's own update check can then download a published
  pack whose folder is newer, which would take over again.
- Nothing is scheduled; run it whenever you want fresh stocks. A run with no
  changes is a single ~110 KB request.

## Tests

```sh
node --test tests/
```

Offline, against a frozen catalogue snapshot in `tests/fixtures/`. The golden hash
asserts the recipe still reproduces the pack the site offers.
