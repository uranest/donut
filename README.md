# donut

Spinning ASCII donut in Ura — structs, loops, and the terminal.

<p align="center">
  <img src="assets/ura-donut.gif" width="560" alt="ascii torus spinning in the terminal">
</p>

```
┌──────────────────────────────────────┐
│  shades = ".,-~:;=!*#$@"             │
│  @heap arena · Grid · Range          │
└──────────────────────────────────────┘
```

## Run

```
ura install
ura main.ura
./main
```

Ctrl+C stops it.

## Demo video

Open `assets/ura-donut.mp4` for the same clip.

## Layout

```
main.ura       entry
src/donut.ura  the spin
src/colors.ura color helpers
assets/        gif + mp4
```

## Depends on

`@/core` (and lockfile friends as needed)

## See also

- [uranest/ura](https://github.com/uranest/ura)
- [uranest.github.io/website](https://uranest.github.io/website)
- [github.com/uranest](https://github.com/uranest)
