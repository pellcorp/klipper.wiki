# Building Klipper

There are two aspects to this.  We have mostly vanilla klipper that runs klippy (so c_helper.so + python) and then we actually need firmware to run the klipper process on the board (mcu) and the nozzle (noz).   

# fw/K1 firmware bin files

The fw/K1 directory is for the existing firmware files copied from the K1_Series_Klipper build process, creating new firmware files is only required when there are substantial differences made in upstream klipper, so building them will be quite adhoc unfortunately.

The current firmware files are from here: https://github.com/K1-Klipper/klipper/tree/master/fw/K1

# Building K1 MCU and Nozzle Firmware

https://github.com/pellcorp/K1_Series_Klipper/wiki/Compile-new-firmware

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

TODO - according to @balla, apparently if we copy over the .so and the .o files we don't need to hack the init.py file, will have to look at that.

You will need to force commit the c_helper.so using something like `git add -f c_helper.so`.   It is important not to commit the .o files though as they are not .gitignored, so don't do something crazy like `git add --all` !!!

