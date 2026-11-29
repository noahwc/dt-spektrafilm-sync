# lab-sync

Fetch the current film stock catalogue from the
[Spektrafilm Pack Creator](https://piratenpanda.github.io/spektrafilm-stock-repo/#install),
build the pack, and install it for the darktable spektrafilm module. This
replaces three manual steps: download the pack in the browser, unzip it into
the packs folder, and add a line to `darktablerc`.

## Usage

```sh
./lab-sync.ts                                            # install the full catalogue
./lab-sync.ts --dry-run                                  # show the plan, change nothing
./lab-sync.ts --stocks kodak_portra_400,cinestill_800t   # install a subset
```

Restart darktable after the run. A second run makes one request and prints
`up to date`.

The script is TypeScript. Node runs it directly. There is no build step, no
`package.json`, and no dependency. Node strips the types (version 22.18 or
later, tested on 26.13). A relative import of a TypeScript file must include
the `.ts` extension.

## Options

The `--stocks` option takes a comma-separated list. It installs only the stocks
that you name, and the papers that their films print on.

The `--dry-run` option shows the pack hash and the paths. It changes no files.

The `--force` option edits `darktablerc` even while darktable runs.

The `--packs` option sets the pack folder. The default is
`~/.local/share/darktable/spektrafilm/packs`.

The `--rc` option sets the config file. The default is
`~/.config/darktable/darktablerc`.

The `--base` option sets the site root. The default is
`https://piratenpanda.github.io/spektrafilm-stock-repo`.

The `help` word shows this text. The `-h` and `--help` flags do the same.

## What it does

1. Fetch `data/catalog.json` from the site.

2. Calculate the pack identity with the FNV-1a recipe that the page uses. The
   folder name must match the `pack_hash` value that darktable reads from
   `pack.json`.

3. Download `pack/pack.json`, both spectral upsampling tables, and each
   selected profile. Check each file against the catalogue sha256. Patch
   `pack.json` the same way as the page's Download pack button: declared tables
   and own `pack_hash`.

4. Write the files to `packs/.lab-sync-*` first. Then rename the folder to
   `packs/<hash>/`. A run that stops early does not leave a partial pack.

5. Write `plugins/darkroom/spektrafilm/default_pack=<hash>` to `darktablerc`.
   All other lines stay the same. The tool does not write while darktable
   runs. The `--force` option overrides this. When darktable exits, it writes
   `darktablerc` again and would drop the line.

6. Report the stocks that are new, changed, or dropped. The comparison pack is
   the one named in `darktablerc`, or the newest other pack folder.

## Notes

- darktable uses one pack for new edits at a time. A pack from this tool
  replaces the darktable stocks for new edits. It does not add to them. An edit
  that already records a pack keeps that pack.

- The tool does not delete old pack folders. Delete them by hand after you are
  sure that no edit uses them.

- Pack format 3 and the `default_pack` line need darktable 5.8, or a master
  build with PR #23236. An older build still uses the new pack, because it
  takes the newest folder in `packs/`. It also ignores the `default_pack` line
  until you upgrade.

- An update check in darktable can download a published pack with a newer
  folder. darktable uses that pack.

- There is no schedule. Run the tool when you want new stocks. A run with no
  changes is one request of about 110 KB.

## Tests

```sh
node --test tests/
```

The tests run offline against a saved catalogue in `tests/fixtures/`. The hash
test checks that the recipe still produces the pack that the site offers.
