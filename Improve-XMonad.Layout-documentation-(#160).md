## Possibly able to merge

- split `Dwindle`'s three layouts up:
  - possible to merge layout `Spiral` with `Spiral`
  - possible to merge layout `Squeeze` with `Column`
  - keep layout `Dwindle` in `Dwindle`
- `GridVariants` and `Grid`
- `LayoutHints`, `HintedTile` and `HintedGrid`
- `MouseResizableTile` and `ResizableTile`
- `MosaicAlt` and `Mosaic`
- `SimpleFloat` and `SimplestFloat`
- `Square` and `Combo`
- `StackTile` and `Dishes`
- `SubLayout` and `Groups`

## Deprecate

- `Cross`
- `Dwindle` (see *Possibly able to merge* too)
- `Mosaic` (see *Possibly able to merge* too)
- `OneBig`
- `Roledex`


## Other things

- rewrite `X.L.OnHost` and make it an utility
- make `PositionStoreFloat` an example of `X.H.PositionStoreHooks`
- `X.L.Fullscreen` -> `X.H.Fullscreen`
- `X.L.IndependentScreens` -> `X.U.IndependentScreens`
- `X.L.LayoutScreens` -> `X.U.LayoutScreens`
- `X.L.Monitor` -> `X.U.Monitor`
- `X.L.ResizableTile` -> `X.L.ResizableTall` 