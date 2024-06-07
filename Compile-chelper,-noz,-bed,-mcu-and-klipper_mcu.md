## Compiling Klipper

For K1 we need to prebuild the klippy/chelper and also build firmware for the Nozzle, Bed, MCU and Klipper MCU.  Normally this stuff would be built by klipper on the host (such as a rpi), unfortunately a K1 does not have a gcc compiler and it would probably be pretty slow anyway

So we need to prebuild:

- klipper/chelper/c_helper.so
- /usr/bin/klipper_mcu
- noz, mcu and bed firmware

**Note:** Technically for our purposes we don't actually need to build the bed firmware as we are not using it for levelling, however we may end up merging in an open source solution to be able to use the levelling sensors in the bed at some point.

# C Helper SO

```
cd klippy/chelper
sudo docker run -ti -v $PWD:$PWD pellcorp/k1-klipper-fw-build /bin/bash -c "cd $PWD && make clean && make"
```

You must commit the .o files and c_helper.so, to prevent klipper trying to recompile them at runtime.  You will need to force commit the c_helper.so using something like `git add -f c_helper.so`.

# Building Nozzle, Bed, Mcu and Klipper MCU

There are actually 4 targets to be built:

- mcu
- nozzle
- bed
- host

You can build them all by just running the build.sh script:

```
docker run -ti -v $PWD:$PWD pellcorp/k1-klipper-fw-build $PWD/build.sh
```

You will find all the firmware output to the outfw/ directory

```
$ ls outfw/
bed0_110_G21-bed0_005_000.bin  klipper_mcu  mcu0_120_G32-mcu0_005_000.bin  noz0_120_G30-noz0_008_000.bin
```
These all get copied to my `pellcorp/creality` repo and the `k1/fw/K1` directory and merged.  This is where the slightly modified S13mcu_update goes looking for the updated firmware files.

**Note:** There are plans to simplify this process a little bit, so the `k1/fw/K1` may change somewhat.

# Reference

- https://github.com/cryoz/K1_Series_Klipper 

The very useful build.sh script solution from cryoz was merged to this repo to make building all 3 firmware bin much simpler, I adjusted the scripts a little and added the new one for the host.

- https://github.com/xand3r40r93/CR4CU220812S11/blob/v1.2.9.15/usr/share/klipper/src/configs/%E4%B8%B2%E5%8F%A3%E5%8D%87%E7%BA%A7MCU%E5%9B%BA%E4%BB%B6.md

- https://github.com/cryoz/K1_tenso_manual/blob/main/README_ENG.md
