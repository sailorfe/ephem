<div align="center">

<img src="./assets/vhs.gif">

# ephem

a minimal, opinionated astrology CLI tool

[![pypi](https://img.shields.io/pypi/v/ephem-cli.svg)](https://pypi.org/project/ephem-cli/) [![license: agpl v3](https://img.shields.io/badge/license-agpl--3-blue.svg)](./LICENSE)

</div>

`ephem` is a Linux-native CLI for astrologers, built on Hellenistic tradition with electional and horary practice in mind. It generates horoscopes and monthly ephemerides from [Swiss Ephemeris 3](https://github.com/aloistr/pyswisseph3)'s compressed NASA JPL ephemerides, and stores time and geodata in a local SQLite database that can be edited as YAML files.

Currently supports:

- 47 sidereal offsets
- Sun, Moon, and eight planets (Mercury–Pluto)
- Part of Fortune
- True and Mean Lunar Nodes
- Colorful [rich](https://github.com/Textualize/rich) output for charts and tables
- Graceful handling of incomplete data

Deliberately out of scope:

- House cusps and placements
- Graphical charts
- Asteroids

### Table of Contents

- [Installation](#installation)
- [Usage](#usage)
    * [Examples](#examples)
    * [Tutorial](#tutorial)
- [Testing](#testing)
- [Acknowledgments](#acknowledgments)
- [License](#license)

<a name="installation"></a>
## Installation

### Build from source (recommended)

> ![WARNING]
> This has only been tested on Debian 13, Alpine Linux 23, and Alpine Linux 25.

1. Install your Python package manager of choice, [pipx](https://pipx.pypa.io/stable/) or [uv](https://docs.astral.sh/uv/).
2. Clone this repository or grab its signed tarball:
   - `git clone https://codeberg.org/sailorfe/ephem`
   - Tarball and signature available in the [Releases](https://codeberg.org/sailorfe/ephem/releases) tab. Verify it with [my GPG key](https://codeberg.org/sailorfe.gpg).
3. `cd ephem` and build with `pipx install .` or `uv tool install .`.

### Packages

`ephem` is on the PyPI as `ephem-cli`, and [distributed on Codeberg](https://codeberg.org/sailorfe/-/packages/pypi/ephem-cli).

```sh
# from PyPI
pipx install ephem-cli
uv tool install ephem-cli

# from Codeberg
pipx install --index-url https://codeberg.org/api/packages/sailorfe/pypi/simple/ ephem-cli
uv tool install --index-url https://codeberg.org/api/packages/sailorfe/pypi/simple/ ephem-cli
```

<a name="usage"></a>
## Usage

```sh
ephem {now,cast,cal,data}
```

- `now` and `cast` to calculate and optionally save charts
- `cal` to calculate monthly ephemerides
- `data` to interact with chart database

By default, `ephem` stores its data like this:

```
~
|-- .config/ephem/config.toml
`-- .local/share/ephem
    |-- charts/
    |   |-- foo.yaml
    |   `-- bar.yaml
    `-- ephem.db
```

<a name="examples"></a>
### Examples

Print a chart for right now:

```sh
ephem now
```

Save your location to avoid typing coordinates every time:

```sh
ephem now -y 30 -x -80 --save-config
```

Cast and save a chart for a specific date and time:

```sh
ephem cast --save 1998-08-26 17:20 "Jeon Soyeon" -z Asia/Seoul -y 37.488167 -x 127.085472
```

Print a monthly ephemeris:

```sh
ephem cal 1989 dec
```

Manage your database:

```sh
# list saved charts
ephem data view

# load a chart at index n
ephem data load n

# delete a chart at index n
ephem data delete n

# sync or create `charts/*.yaml`
ephem data sync
```
<a name="tutorial"></a>
### Tutorial

For more detailed examples, see [the `ephem` tutorial](https://sailorfe.codeberg.page/ephem).

<a name="testing"></a>
## Testing

`ephem` has a test suite. Run it with:

```sh
make test
```

These tests currently focus on CLI behavior and database interactions since core calculations are handled by the Swiss Ephemeris.

<a name="acknowledgments"></a>
## Acknowledgments

`ephem` draws inspiration from:

- [Swiss Ephemeris](https://www.astro.com/swisseph/swephinfo_e.htm) and [Astro.com](https://www.astro.com/horoscope)
- [Astrolog](https://astrolog.org/astrolog.html) by Walter Pullen
- [Planetdance](http://www.jcremers.com/Home.html) by Jean Cremers
- *The American Ephemeris* by Neil F. Michelsen and Rique Pottenger
- *Astrological Chart Calculations* by Bruce Scofield

<a name="license"></a>
## License

Licensed under AGPL v3 per the Swiss Ephemeris. See [LICENSE](./LICENSE) file for details.
