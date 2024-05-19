# Building Klipper

There are two aspects to this.  We have mostly vanilla klipper that runs klippy (so c_helper.so + python) and then we actually need firmware to run the klipper process on the board and the nozzle.   This firmware needs to be built with the https://github.com/CrealityOfficial/K1_Series_Klipper or a fork of the same, to produce the firmware files, this is because mainline klipper does not support the MCUs and also the nozzle mcu bootloader will be soft bricked if the firmware file does not have the right checksum.

# K1 Firmware files

The fw/K1 directory is for the existing firmware files copied from the K1_Series_Klipper build process, creating new firmware files is only required when there are substantial differences made in upstream klipper, so building them will be quite adhoc unfortunately.

The current firmware files are from here:
https://github.com/K1-Klipper/klipper/tree/master/fw/K1

At some point I will have to build new nozzle firmware at least, at that point I will be looking to the approach used by this fork of k1-series klipper which has a build.sh script for building the mcu, bed and nozzle firmware: https://github.com/cryoz/K1_Series_Klipper

## TODO

I probably should investigate building the MCU firmware as its very old, and perhaps things like the `bl24c16f` might actually work, but currently we disable it because the MCU firmware is so old.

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

You will need to force commit the c_helper.so using something like `git add -f c_helper.so`.   It is important not to commit the .o files though as they are not .gitignored, so don't do something crazy like `git add --all` !!!

# References

https://github.com/xand3r40r93
