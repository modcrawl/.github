<div align="center">

<img src="https://modcrawl.github.io/readme/banner.png" alt="modcrawl banner" />

# modcrawl

Detect, inspect, and analyze Minecraft mods and plugins from JAR files.

[Website](https://modcrawl.github.io) · [Commands](https://modcrawl.github.io/docs/commands) · [Guides](https://modcrawl.github.io/docs/client-side-mods) · [Rust](https://modcrawl.github.io/docs/rust) · [TypeScript](https://modcrawl.github.io/docs/typescript)

[![Docs](https://img.shields.io/badge/docs-modcrawl.github.io-d8b4fe?style=flat-square)](https://modcrawl.github.io)
[![crates.io](https://img.shields.io/crates/v/modcrawl?style=flat-square)](https://crates.io/crates/modcrawl)
[![npm](https://img.shields.io/npm/v/modcrawl?style=flat-square)](https://www.npmjs.com/package/modcrawl)
[![docs.rs](https://img.shields.io/docsrs/modcrawl?style=flat-square)](https://docs.rs/modcrawl)
[![License](https://img.shields.io/github/license/SirCesarium/modcrawl?style=flat-square)](https://github.com/SirCesarium/modcrawl/blob/main/LICENSE)

</div>

`modcrawl` is a CLI, a Rust library and an npm package for modpackers and server admins. Point it at a folder of JARs and it reports the loader, dependencies, client or server side, duplicate classes and mixin conflicts without unzipping anything by hand.

<div align="center">

<img src="https://modcrawl.github.io/readme/create-metadata.png" alt="modcrawl analyzing Create mod metadata" />

</div>

## Quickstart

```bash
modcrawl loader MyMod.jar
modcrawl metadata MyMod.jar
modcrawl dep MyMod.jar
modcrawl side mods/
modcrawl mixins mods/ --overlaps
modcrawl dupes *.jar
```

Every command accepts files, directories or standard input, and every command supports `--json`.

## Install

```bash
cargo install modcrawl
npm install modcrawl
```

Prebuilt binaries for Windows, Linux and macOS are on the [releases page](https://github.com/SirCesarium/modcrawl/releases).

## Supported loaders

| Loader                 | Type    |
| ---------------------- | ------- |
| NeoForge               | Mods    |
| Fabric                 | Mods    |
| Forge                  | Mods    |
| Forge (legacy `<1.12`) | Mods    |
| Quilt                  | Mods    |
| Bukkit                 | Plugins |
| Paper                  | Plugins |
| Bungee                 | Plugins |
| Velocity               | Plugins |

## Source

The CLI, Rust library and npm package live in [SirCesarium/modcrawl](https://github.com/SirCesarium/modcrawl). Documentation is at [modcrawl.github.io](https://modcrawl.github.io).

Released under the [MIT license](https://github.com/SirCesarium/modcrawl/blob/main/LICENSE).
