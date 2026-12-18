# ZSE41 Double Gate Sensor Mount

A pipe-gate mount for the Zooz ZSE41 Z-Wave open/close sensor, for double
gates: the sensor rides on one gate leaf, the magnet on the other, both held
on the gate pipe by worm-gear hose clamps. No drilling into the gate.

From the Automatic Fanatic channel: video coming soon.

| Sensor base (V-block) | Sensor pod |
|---|---|
| ![Base](images/base.png) | ![Sensor pod](images/sensor_pod.png) |
| **Magnet clip, original ZSE41 magnet** | **Magnet clip, 1" × 3/4" block magnet** |
| ![Magnet clip, original magnet](images/magnet_clip_original.png) | ![Magnet clip, large block magnet](images/magnet_clip_large_block.png) |

## How it works

- **Base**: a 72 × 29.9 mm block with a 90° V-groove that sits on a round
  gate pipe (about 16 to 38 mm diameter). Two slots under the V each take a
  hose clamp band (up to 13.5 mm wide). Four heat-set inserts on the flat
  side hold the sensor pod.
- **Sensor pod**: holds the ZSE41 on its edge in a closed pocket, screws onto
  the base with four screws. A groove around the pocket takes the TPU seal
  cord. Small notches on the pod mark where the reed switch is, so you can
  line the magnet up with it.
- **Spacers** (2, 4, 8 mm): go between the base and the sensor pod to move
  the sensor out toward the magnet, so the two are close enough for the
  sensor to read open/closed when the gates meet in the middle.
- **Magnet clip**: saddles on a 33.4 mm pipe (1" Schedule 40) and is held by
  the same kind of hose clamp, in a 1 mm groove so the band sits flush. The
  magnet goes in a pocket that opens toward the pipe, with a printed keeper
  behind it: once clamped, the pipe holds the magnet in. Crush ribs keep it
  from rattling. Two versions:
  - **Original magnet**: for the magnet that comes with the ZSE41.
  - **Large block**: for a 1" × 3/4" × 0.2" (25.4 × 19.05 × 5.08 mm) block
    magnet, bigger and stronger than the original.

## Parts to print

| File | Qty | Notes |
|---|---|---|
| `stl/base.stl` | 1 | |
| `stl/sensor_pod.stl` | 1 | |
| `stl/seal_cord_TPU_95A_or_85A.stl` | 1 | TPU 95A or 85A |
| `stl/spacer_2mm.stl`, `spacer_4mm.stl`, `spacer_8mm.stl` | as needed | optional |
| `stl/magnet_clip_original_magnet.stl` + `stl/magnet_keeper_original_magnet.stl` | 1 each | **or** the large block pair |
| `stl/magnet_clip_large_block.stl` + `stl/magnet_keeper_large_block.stl` | 1 each | **or** the original magnet pair |

STEP files of every part are in `step/` for remixing, and the SolidCraft
sources (parametric: pipe size, magnet size and so on) are in `source/`.

## Print settings

These go outside, so print the rigid parts in **ASA** (UV and heat
resistant; PLA will sag and go brittle in the sun, PETG is a weaker second
choice). ASA warps, so use an enclosed printer.

- **Rigid parts**: ASA, Bambu Studio's default *0.20 mm Standard* process
  with the ASA filament profile. Nothing else changed.
- **Seal cord**: TPU 95A or 85A, the slicer's default TPU profile.
- **Supports**: none. Every part prints in the orientation of its STL:
  - base: flat side (insert holes) down; the strap slots bridge
  - sensor pod: plate down; the top of the sensor pocket bridges
  - magnet clips: flat top down, saddle up; the band groove bridges
  - keepers, spacers, seal cord: flat

The STEP files keep the design's orientation, so the magnet clips come in
upside down from how they print.

## Hardware

- 1 × Zooz ZSE41 open/close sensor
- 3 × worm-gear hose clamps, 3/4" to 1-3/4" range (band up to 13.5 mm wide):
  two for the sensor base, one for the magnet clip
- 4 × ruthex M3 heat-set inserts (the holes are 4.2 mm, 7 mm deep)
- 4 × M3 socket head cap screws; any M3 assortment covers it. The pod
  plate is 4 mm thick under the head, so pick the length for your spacers
  (4 to 6 mm of thread in the insert):

  | Spacers under the pod | Screw |
  |---|---|
  | none | M3 × 10 |
  | 2 mm | M3 × 12 |
  | 4 mm | M3 × 12 or 14 |
  | 6 mm (2 + 4) | M3 × 14 or 16 |
  | 8 mm | M3 × 16 |

- Magnet: the one that comes with the ZSE41, or a 1" × 3/4" × 0.2" block
  magnet (ours came in a 3-pack from Lowe's, item #431043)

## Assembly

1. Press the four heat-set inserts into the flat side of the base.
2. Lay the seal cord in the groove on the sensor pod.
3. Put the ZSE41 in the pod and screw the pod to the base (with spacers
   between them if you need them).
4. Put the base's V on the gate pipe, run a hose clamp through each of the
   two slots and around the pipe, and tighten both.
5. Put the magnet in the magnet clip, then the keeper behind it.
6. Hold the clip against the other gate pipe, across from the reed switch
   mark on the pod, and clamp it on with the band in the groove.
7. Close the gates and check that the sensor reports closed. If it doesn't,
   add spacers under the pod (2, 4, 8 mm, stacked if needed) until it does,
   and use longer screws to match.

## License

[CC BY 4.0](../LICENSE): © Automatic Fanatic LLC. You may share and remix these files, also commercially, as long as you credit the original.
