# nelgau-kicad-lib

My personal KiCad libraries :)

## Later

- Build the solder mask opening into the BGA footprints (and other
  fine-pitch parts) as a footprint override, instead of relying on the
  board's global solder mask expansion. Whether a BGA pad is solder-mask-
  defined or not is part of the part's design, so it belongs with the part;
  as it is, a board with a different global setting quietly changes it.
  The hicart boards use 0.05 mm, so the BGA override would be 0.05 too
  (non-solder-mask-defined). The board's global setting stays as the fab's
  general margin.
