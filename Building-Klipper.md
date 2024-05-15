# Building Klipper

There are two aspects to this.  We have mostly vanilla klipper that runs klippy (so c_helper.so + python) and then we actually need firmware to run the klipper process on the board and the nozzle.   This firmware needs to be built with the https://github.com/CrealityOfficial/K1_Series_Klipper or a fork of the same, to produce the firmware files, this is because mainline klipper does not support the MCUs and also the nozzle mcu bootloader will be soft bricked if the firmware file does not have the right checksum.

This fork of the K1 Series klipper seems like it has the most potential for ease of use, because it has a build.sh script to just build the firmware.

https://github.com/cryoz/K1_Series_Klipper

# K1 Firmware files

The fw/K1 directory is for the existing firmware files copied from the K1_Series_Klipper build process, creating new firmware files is only required when there are substantial differences made in upstream klipper, so building them will be quite adhoc unfortunately.

# C Helper SO

You need the MIPS tool chain for building the C Helper SO, it can be downloaded here:
https://github.com/ballaswag/k1-discovery/releases/download/1.0.0/mips-gcc720-glibc229.tar.gz

So you extract this tar.gz and add the bin directory to the path, and then you can just run make, so something like:

```
wget https://github.com/ballaswag/k1-discovery/releases/download/1.0.0/mips-gcc720-glibc229.tar.gz -P $HOME
tar -zxvf $HOME/mips-gcc720-glibc229.tar.gz -C $HOME
export PATH=$PATH:$HOME/mips-gcc720-glibc229/bin/
make
```

# Patches

There looks to be some patches in kl-klipper that may be required, its not clear to me yet which ones are required, many of the commits to k1-klipper are config files and prtouch specific stuff which I do not need.

