I have various branches for my klipper fork but they are all for the K1 series of printers.

# Branches

The `master` branch is for chelper and klippy and has very little creality code left.   Use this if you want to use my [Simple AF K1 Klipper](https://github.com/pellcorp/creality/wiki/K1-Stock-Mainboard-Less-Creality) without a prtouch.

The `k1_series_klipper` branch is CrealityOfficial/K1_Series_Klipper code rebased onto latest klipper3d/klipper, this has prtouch code removed and is used to produce MCU firmware.

The `k1_series_klipper_prtouch` branch is CrealityOfficial/K1_Series_Klipper code rebased onto latest klipper3d/klipper, but the prtouch code is still there, I don't really have a use for it at this stage.

The `old_k1_series_klipper` branch is CrealityOfficial/K1_Series_Klipper plus some config files and build scripts to make it possible to rebuild original firmware files more easily, mostly here for reference purposes.

The old_k1_series_klipper can currently not build the host firmware due to a compilation failure, but its only there for historic reasons only so I am not worried about it.

# References

- https://github.com/K1-Klipper/klipper
- https://github.com/CrealityOfficial/K1_Series_Klipper
- https://github.com/cryoz/K1_Series_Klipper
