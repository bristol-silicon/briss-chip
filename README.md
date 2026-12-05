<p align="center"><img src="https://raw.githubusercontent.com/bristol-silicon/.github/main/assets/social-briss-chip.svg" alt="briss-chip · Team OR" width="100%"></p>

# briss-chip

[![tests](../../actions/workflows/test.yaml/badge.svg)](../../actions/workflows/test.yaml) [![gds](../../actions/workflows/gds.yaml/badge.svg)](../../actions/workflows/gds.yaml) ![Team OR](https://img.shields.io/badge/team-OR-FFB454?style=flat-square) [![docs](https://img.shields.io/badge/docs-briss--docs-5CC8FF?style=flat-square)](https://bristol-silicon.github.io/briss-docs/)

The whole **Bristol Silicon Society (BriSS)** chip: the [TinyQV](https://github.com/MichaelBell/tinyQV) RISC-V CPU plus our own peripherals, built for the Tiny Tapeout GF180 shuttle (TTGF27a, April 2027). Owned by **OR**, who bring each team's peripheral in from its `periph-*` repo.

- 🗺️ How the chip fits together: [system-spec.md](https://github.com/bristol-silicon/briss-docs/blob/main/system-spec.md)
- 🧩 The peripherals: [teams.md](https://github.com/bristol-silicon/briss-docs/blob/main/teams.md)

---

*The rest of this README is from the original TinyQV project.*

# TinyQV - A Risc-V SoC for Tiny Tapeout

This version of TinyQV is similar to the competition versions on [ttsky25a](https://github.com/TinyTapeout/ttsky25a-tinyqv), but adapted for gf180mcu.

There's one significant difference - this version contains logic to configure the QSPI flash and PSRAM chips after reset, so bring-up doesn't rely so heavily on configuration being done by the TT demo board.

See the [micropython](micropython/) directory for notes on testing with TinyQV Micropython.

# Tiny Tapeout Verilog Project Template

- [Read the documentation for project](docs/info.md)

## What is Tiny Tapeout?

Tiny Tapeout is an educational project that aims to make it easier and cheaper than ever to get your digital and analog designs manufactured on a real chip.

To learn more and get started, visit https://tinytapeout.com.

## Set up your Verilog project

1. Add your Verilog files to the `src` folder.
2. Edit the [info.yaml](info.yaml) and update information about your project, paying special attention to the `source_files` and `top_module` properties. If you are upgrading an existing Tiny Tapeout project, check out our [online info.yaml migration tool](https://tinytapeout.github.io/tt-yaml-upgrade-tool/).
3. Edit [docs/info.md](docs/info.md) and add a description of your project.
4. Adapt the testbench to your design. See [test/README.md](test/README.md) for more information.

The GitHub action will automatically build the ASIC files using [LibreLane](https://www.zerotoasiccourse.com/terminology/librelane/).

## Enable GitHub actions to build the results page

- [Enabling GitHub Pages](https://tinytapeout.com/faq/#my-github-action-is-failing-on-the-pages-part)

## Resources

- [FAQ](https://tinytapeout.com/faq/)
- [Digital design lessons](https://tinytapeout.com/digital_design/)
- [Learn how semiconductors work](https://tinytapeout.com/siliwiz/)
- [Join the community](https://tinytapeout.com/discord)
- [Build your design locally](https://www.tinytapeout.com/guides/local-hardening/)

## What next?

- [Submit your design to the next shuttle](https://app.tinytapeout.com/).
- Edit [this README](README.md) and explain your design, how it works, and how to test it.
- Share your project on your social network of choice:
  - LinkedIn [#tinytapeout](https://www.linkedin.com/search/results/content/?keywords=%23tinytapeout) [@TinyTapeout](https://www.linkedin.com/company/100708654/)
  - Mastodon [#tinytapeout](https://chaos.social/tags/tinytapeout) [@matthewvenn](https://chaos.social/@matthewvenn)
  - X (formerly Twitter) [#tinytapeout](https://twitter.com/hashtag/tinytapeout) [@tinytapeout](https://twitter.com/tinytapeout)
  - Bluesky [@tinytapeout.com](https://bsky.app/profile/tinytapeout.com)
