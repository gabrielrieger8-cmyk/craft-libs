# pyxis fork of craft-libs

`main` = the craft-libs revision the Craft apps pin for `craft-web-host`
(`2e2312dd`, storytold/craft-libs#420) plus one patch:

- **web-host: `&hostOrigin=`** — a host may frame the app from another origin, an opaque one
  included (`<iframe sandbox="allow-scripts">`, as pyxis does), by naming its own origin in the
  URL. Only `window.parent` speaking from exactly that origin is heard, and messages go to it
  alone. A value that is not exactly an `http(s)` origin turns the bridge off. Without the
  parameter nothing changes.

The pyxis forks of the Craft apps (github.com/gabrielrieger8-cmyk/{gridcraft,pdfcraft,wordcraft,deckcraft})
use it through `[patch."https://github.com/storytold/craft-libs"]` in their root `Cargo.toml`. To
move it to a newer craft-libs: rebase this branch onto the rev the apps pin, push, and bump the
rev in the apps' patch section.
