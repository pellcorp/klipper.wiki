There are two aspects to this, we have mostly vanilla klipper that runs on the MIPS board, but then we need to actually build K1 specific firmware for the nozzle and primary mcu, which has to be done via the https://github.com/CrealityOfficial/K1_Series_Klipper repository or a fork of the same, to produce the firmware files.  

This fork of the K1 Series klipper seems like it has the most potential for ease of use, because it has a build.sh script to just build the firmware.

https://github.com/cryoz/K1_Series_Klipper

# K1 Firmware files

The fw/K1 directory is for the existing firmware files copied from the K1_Series_Klipper build process, creating new firmware files is only required when there are substantial differences made in upstream klipper, so building them will be quite adhoc unfortunately.

# C Helper SO

You need the MIPS tool chain for building the C Helper SO, it can be downloaded here:
https://github.com/ballaswag/k1-discovery/releases/download/1.0.0/mips-gcc720-glibc229.tar.gz

# Patches

There looks to be some patches in kl-klipper that may be required, its not clear to me yet which ones are required, many of the commits to k1-klipper are config files and prtouch specific stuff which I do not need.

## Possible Patches

- sent_time alteration in clocksync.py:
    https://github.com/Klipper3d/klipper/commit/dc3f84e3f888644294e44374452918b3272c23f9

- Add supporting def for get_pin_info to stepper.py:
    https://github.com/Klipper3d/klipper/commit/b153c0eca66ca3aa3754aecde4264afd497c0e8b

- Update homing.py to fiz self.stepper_z_sensorless_flag missing:
    https://github.com/Klipper3d/klipper/commit/44a6a3fcd17473de2a6cb095e2bea83490a04192

- Update toolhead to backfill move queue:
        https://github.com/Klipper3d/klipper/commit/4826595b4dba5962aa456fee4d2fcb41b8e95802

- noncritical mcus:
    https://github.com/Klipper3d/klipper/commit/e620de1fdacfa81528ce63bf9f0e446fd3e0e857

- support klipper mcus:
    https://github.com/Klipper3d/klipper/commit/499de9ee7e78448e61cfc9cf7e553e39c9b6dfc6
    

## Likely patches

- add patch to temp mcu for gd32 soc:
    https://github.com/Klipper3d/klipper/commit/693d1e51813c3db292e05612f1f14ea97af1bbc3

