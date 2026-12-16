# Credits

## Orchard Core (concepts only)

Lucent's module vocabulary borrows ideas from [Orchard Core](https://github.com/OrchardCMS/OrchardCore),
the open-source .NET CMS by the .NET Foundation and contributors, licensed under the BSD 3-Clause License
([LICENSE.txt](https://github.com/OrchardCMS/OrchardCore/blob/main/LICENSE.txt)).

Ideas taken, re-implemented from scratch:

- **Modules you can switch on and off** (Orchard "features"): Settings › Modules hides a widget module from the
  dock and the picker without losing its place in the layout (`disabledModules`).
- **Recipes**: a JSON file that sets up a site in one step in Orchard; here a `.lucent-recipe.json` holds a dock
  layout and its look.
- **Declared capabilities per module** (Orchard module manifests): each widget lists what it reads or changes on
  the PC (`capabilities`), shown as badges in Settings › Modules.

No Orchard Core source code, assets or text are included in Lucent.

## Libraries

Dependencies keep their own licenses, listed in `Cargo.toml` and the crates' manifests (winit, wgpu, the `windows`
crate, rusqlite, reqwest and the others). `vendor/glyphon` is a patched copy of
[glyphon](https://github.com/grovesNL/glyphon) (MIT, Apache 2.0 or zlib). The Inter typeface is under the SIL Open Font
License (`licenses/Inter-LICENSE.txt`). Glyphs come from [Lucide](https://lucide.dev) ([ISC](licenses/Lucide-LICENSE.txt)).
Brand logos belong to their owners.

The updater uses [ring](https://crates.io/crates/ring/0.17.14) for Ed25519 and SHA-256. Its
[license notices](licenses/ring-LICENSE.txt) are included in the installer.

Geist and Geist Mono are Copyright 2024 The Geist Project Authors and are distributed under the [SIL Open Font License 1.1](licenses/Geist-LICENSE.txt).
