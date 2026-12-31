# rune-desktop

What the Rune toolkits of the Linux desktops share: part of the toolkits for the [Rune](https://github.com/anomalyco/rune) UI framework.

The app shell, widget state, icon themes, saved windows and test helpers that the toolkits below
build on. It has no look of its own: an app uses the toolkit of its desktop, not this.

## Use it

Rune has no releases yet, so this isn't on crates.io. Depend on it by git revision, and take the same
Rune revision as `Cargo.toml` here. It needs Rust 1.99.

## The other toolkits

| Desktop | Toolkit |
|---|---|
| GNOME | [rune-adwaita](https://github.com/hanthor/rune-adwaita) |
| KDE Plasma | [rune-plasma](https://github.com/hanthor/rune-plasma) |
| COSMIC | [rune-libcosmic](https://github.com/hanthor/rune-libcosmic) |
| Niri | [rune-dux](https://github.com/hanthor/rune-dux) |
| Xfce | [rune-xfce](https://github.com/hanthor/rune-xfce) |
| Pantheon | [rune-pantheon](https://github.com/hanthor/rune-pantheon) |
| Shared by all | this one |

This was `crates/rune-desktop` in rune-adwaita, and its history came along.
