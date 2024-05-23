This firmware needs to be built with this repository as its a fork of K1-Series-Klipper.  

# Building

The very useful build.sh script solution from cryoz was merged to this repo to make building all 3 firmware bin much simpler, even though we don't use the bed, I left the scripts as default when bringing in the commit from cryoz repo.

There are actually 4 targets to be built, currently the build.sh only supports building 3 of them, so we need to build:

- mcu
- nozzle
- bed
- host

I have updated the build scripts from cryoz to handle the host build too

So you can just run:

```
docker run -ti -v $PWD:$PWD pellcorp/k1-klipper-fw-build $PWD/build.sh
```



**Source:** https://github.com/cryoz/K1_tenso_manual/blob/main/README_ENG.md

# Reference

- https://github.com/cryoz/K1_Series_Klipper 

- https://github.com/xand3r40r93/CR4CU220812S11/blob/v1.2.9.15/usr/share/klipper/src/configs/%E4%B8%B2%E5%8F%A3%E5%8D%87%E7%BA%A7MCU%E5%9B%BA%E4%BB%B6.md

- https://github.com/cryoz/K1_tenso_manual/blob/main/README_ENG.md

# Notes

- main mcu: gd32f303xe
- leveling mcu: gd32e230x8
- nozzle mcu: gd32f303xb
