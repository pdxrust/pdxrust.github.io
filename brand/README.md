# Brand assets

## Logo

The main logo is Ferris on an outline of Oregon, over the "PDXRust" lettering.
The GitHub and Discord avatars use it. The site header uses the icon (the logo
without lettering) followed by the wordmark (the lettering alone).

<!-- markdownlint-disable line-length -->

| File                                     | Use                                                            |
| ---------------------------------------- | -------------------------------------------------------------- |
| `pdxrust-logo-avatar.svg`                | Square avatar on the site's dark background                    |
| `png/pdxrust-logo-avatar-{64..1024}.png` | GitHub and Discord avatars (512), Buttondown icon              |
| `pdxrust-logo-dark-bg.svg`               | Square transparent logo for dark backgrounds                   |
| `pdxrust-logo-light-bg.svg`              | Square transparent logo in the original black and orange       |
| `pdxrust-logo-icon-dark-bg.svg`          | Icon for dark backgrounds, copied to `static/logo.svg`         |
| `pdxrust-logo-icon-light-bg.svg`         | Icon for light backgrounds                                     |
| `pdxrust-wordmark-dark-bg.svg`           | Wordmark for dark backgrounds, copied to `static/wordmark.svg` |
| `pdxrust-wordmark-light-bg.svg`          | Wordmark for light backgrounds                                 |

<!-- markdownlint-enable line-length -->

The outline and lettering use the site foreground color `#f3ece6` on dark
backgrounds and black on light ones. Ferris keeps its own colors everywhere.

The avatar's padding lets a circular crop keep the lettering whole and trim only
the tips of the outline's bottom corners. The logo is too detailed below 64 px,
so the favicon uses the gear mark.

The original avatar exists only as a 460 px JPEG, so the outline and lettering
are traced from it. Ferris is the official artwork, placed at the same size and
position. Two changes match it to the original. The body's orange-to-yellow
gradient is flat `#F74C00`. The smile lines are cut out, so the background shows
through.

## Gear mark

| File                                | Use                                     |
| ----------------------------------- | --------------------------------------- |
| `pdxrust-avatar.svg`                | Square gear avatar on a dark background |
| `png/pdxrust-avatar-{32..1024}.png` | Gear avatar in PNG sizes                |
| `pdxrust-mark-dark-bg.svg`          | Transparent gear for dark backgrounds   |
| `pdxrust-mark-light-bg.svg`         | Transparent gear for light backgrounds  |

`static/favicon.svg` is drawn from the same gear.

## Regenerating PNG files

Regenerate the PNG files after changing an SVG:

```sh
for s in 64 128 256 512 1024; do
  rsvg-convert -w $s -h $s pdxrust-logo-avatar.svg -o png/pdxrust-logo-avatar-$s.png
done
rsvg-convert -w 512 -h 512 pdxrust-logo-dark-bg.svg -o png/pdxrust-logo-dark-bg-512.png
rsvg-convert -w 512 -h 512 pdxrust-logo-light-bg.svg -o png/pdxrust-logo-light-bg-512.png

for s in 32 64 128 256 512 1024; do
  rsvg-convert -w $s -h $s pdxrust-avatar.svg -o png/pdxrust-avatar-$s.png
done
rsvg-convert -w 512 pdxrust-mark-dark-bg.svg -o png/pdxrust-mark-dark-bg-512.png
rsvg-convert -w 512 pdxrust-mark-light-bg.svg -o png/pdxrust-mark-light-bg-512.png
```

The lettering in every file is drawn as paths, so nothing depends on installed
fonts.

## Attribution

Ferris is `rustacean-orig-noshadow.svg` from
[rustacean.net](https://rustacean.net/), by Karen Rustad Tölva, public domain.

The gear is from `logo/rust-logo-gear-only.svg` in
[rust-lang/rust-artwork](https://github.com/rust-lang/rust-artwork), © Rust
Foundation, licensed
[CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/). It was recolored and
the "PDX" lettering added. Rust and the Rust logo are trademarks of the Rust
Foundation. PDX Rust is a community meetup, not an official Rust Project group,
and this mark doesn't imply endorsement by the Rust Project.
