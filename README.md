# Roadmap

## PyGlossary 6.0 (2026 or 2027)

- Drop all deprecated API:

  - Remove `glossary_v1.py`, `tests/deprecated/`, `scripts/test-deprecated.sh`

    - Change `glossary.py`: replace `glossary_v1` with `glossary_v2`
    - `pyglossary.Glossary` will become `glossary_v2.Glossary`

  - Search `DeprecationWarning` and remove all these API, including:

    - `info: dict[str, Any] | None = None` argument to `Glossary()`
    - `Glossary`: `format` arguments to `directRead` and `write` methods
      - Users must rename it to `formatName`

    - `plugin_prop.py`: Drop support for `format` variable in plugins:
      - Users must rename it to `name`

- Switch to `$XDG_CONFIG_HOME/pyglossary` as config dir on Linux/BSD (`core.py`)

- Use `$XDG_CACHE_HOME/pyglossary` (if `XDG_CACHE_HOME` is set) as cache dir on Linux/BSD (`core.py`)

- Switch to `toml` for config file (use `tomllib` from standard lib)

- Config: remove `enable_alts`, `--alts` and `--no-alts` (legacy feature)

- Config: replace `skip_resources` with `resources`:

  - `--skip-resources` flag becomes `--no-resources`

- Config: replace `color.*` keys with new keys

  - `color.enable.cmd.unix` -> `cmd.color.enable.unix`
  - `color.enable.cmd.windows` -> `cmd.color.enable.windows`
  - `color.cmd.critical` -> `cmd.color.critical`
  - `color.cmd.error` -> `cmd.color.error`
  - `color.cmd.warning` -> `cmd.color.warning`

- Switch from `bword://` to `entry://`, see [entry-links.md](https://github.com/ilius/pyglossary/blob/dev/doc/dev/entry-links.md)

- Changes in `info_writer.py`
  - Rename `word_count` to `entry_count`
  - Rename `bword_count` to `entry_link_count`

- Remove `SkipEntriesWithDuplicateHeadword` class and `skip_duplicate_headword` config
	Instruct users to use `prevent_duplicate_terms` config instead.
	It was originally added per request of issue [#365](https://github.com/ilius/pyglossary/issues/365), and was released in version 4.6.0.

- Search and replace `unescape_word_links` with `unescape_term_links`

- Aard2 Writer: remove `.slob` file (if exists) before write (to avoid error).

- Kobo Writer: create zip file automatically (in place of the folder, without giving `.zip` extension)

- AppleDict writer: rename option `indexes` to `index_lang` (breaking change)

- Rename all `word_title` options to `term_title` (breaking change)

- Replace all `hf.element("font", ...)` with `hf.element("span", ...)`
  Unless it's already in a `<div>`

- AppleDict: rename `xsl` option to `xsl_path`

## PyGlossary 6.1

**Branch: `v6.1`**

- `GlossaryInfo`: add `__getattr__` and `__setattr__` methods

- Add `glossary_v3.py`, turn `glossary_v2.py` into a wrapper around it

  - Do not inherit from `GlossaryInfo`, add `self.info = GlossaryInfo()`

    - `glos.setInfo(key, value)` -> `glos.info[key] = value`
    - `glos.getInfo(key)` -> `glos.info[key]`
    - `glos.getExtraInfos(excludeKeys)` -> `glos.info - excludeKeys`
    - `glos.author` -> `glos.info.author`
    - `glos.sourceLang` -> `glos.info.sourceLang`
    - `glos.targetLang` -> `glos.info.targetLang`
    - `glos.sourceLangName` -> `glos.info.sourceLangName`
    - `glos.targetLangName` -> `glos.info.targetLangName`
    - `glos.titleTag` -> `glos.info.titleTag`
    - `glos.detectLangsFromName` -> `glos.info.detectLangsFromName`

  - Break `Glossary` class functionality up into several classes, for example

    - `GlossaryConvertor`
    - `GlossaryCreator`
    - `MemoryLoadedGlossary`
    - `SQLiteLoadedGlossary`

## PyGlossary 7.0

- Create a new repo
  - Discard the history before `3.0.0`
    - Create an empty/initial branch named `main` in current repo
    - `git checkout -- 3.0.0`
    - Review file paths and large files
    - `git commit -m "version 3.0.0"`
  - Summerize the history between `3.0.0` and `4.0.0`
    - Each tag becomes a commit
    - Commit messages:
      - `version 3.0.1`
      - `version 3.0.2`
      - Etc
  - Move this `main` branch into a new repo
  - Rename and archive existing repo
  - Push the new repo
  - Move discussions and issues?

## StarCalendar 4.0 (2026)

- Rename `scal3` package to `scal4`

- Migrate from `sha1` to `sha256` for event object hashes

- Rename Jalali calendar to Persian calendar

- Organize/move config parameters into namespaces / classes

  - Rename `labelBox` (Year & Month Bar) main win item/module to `yearMonthBar`
  - Changes in `Font` objects:
    - Replace bold (bool) property with weight (int)
      - `Pango.Weight` ranges from 100 to 1000 (400=NORMAL), let's divide that by 10
    - Save/load as dict (currently it's list)
  - Move `activeCalTypes` and `inactiveCalTypes` config params out of `core.py`
    - Save/load in `scal3.cal_types` module in `cal_types.toml` file

- Migrate from `bson` to `msgpack` for event object files

  - Package `u-msgpack-python`: **pure Python, platform-independent**

    - Size (kB): whl=18, deb:trixie=10, ub:oracular=8.3, arch=22
    - LOC (main folder, no empty lines): 1037 (in one file)
    - [Github](https://github.com/vsergeev/u-msgpack-python)
    - [PyPI](https://pypi.org/project/u-msgpack-python/)
    - [Debian stable](https://packages.debian.org/bookworm/python3-u-msgpack)
    - [Ubuntu](https://packages.ubuntu.com/oracular/python3-u-msgpack)
    - [ArchLinux](https://archlinux.org/packages/extra/any/python-u-msgpack/)

  - Package `msgpack-python`: **platform-dependent**

    - Size (kB, amd64): whl=400, deb:trixie=82, ub:oracular=78, arch=95, fedora=107
    - LOC (main folder, no empty lines): 1020 Python + 1620 C (.h)
    - Many architectures in repos of Debian, Ubuntu, Fedora
    - ArchLinux: **only x86_64**
    - [PyPI](https://pypi.org/project/msgpack/)
    - [Github](https://github.com/msgpack/msgpack-python)
    - [Debian](https://packages.debian.org/bookworm/python3-msgpack)
    - [Ubuntu](https://packages.ubuntu.com/oracular/python3-msgpack)
    - [Fedora](https://packages.fedoraproject.org/pkgs/python-msgpack/python3-msgpack/)
    - [ArchLinux](https://archlinux.org/packages/extra/x86_64/python-msgpack/)

  - Both modules have `packb` and `unpackb` funcs. Their API for extended types seem to be different. But we already convert everything to/from basic types (bool, int, float, str, list, dict) for saving/loading json. So it's probably fine to support both modules.

- Migrate from `json` to `toml` for config files

  - Package `tomlkit`: Style-preserving, can parse and dump/encode

    - Size (kB): whl=38, deb:trixie=41, ub:oracular=36, arch=102, fedora=112
    - [PyPI](https://pypi.org/project/tomlkit)
    - [Github](https://github.com/python-poetry/tomlkit)
    - [Debian](https://packages.debian.org/bookworm/python3-tomlkit)
    - [Ubuntu](https://packages.ubuntu.com/oracular/python3-tomlkit)
    - [Fedora](https://packages.fedoraproject.org/pkgs/python-tomlkit/python3-tomlkit/)
    - [ArchLinux](https://archlinux.org/packages/extra/any/python-tomlkit/)

- Script to migrate from `~/.starcal3` to `~/.starcal4`

  - Export all event groups, accounts and trash to JSON file, then import them to starcal4


## AyanDict v3.0 (2026)

- Github action for building for Windows (AMD64 and ARM)

## `starcal-server`

- Migrate to GraphQL
- Try switching from MongoDB to [FerretDB](https://github.com/FerretDB/FerretDB)
