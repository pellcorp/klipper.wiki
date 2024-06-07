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

You will find all the firmware output to the outfw/ directory

```
$ ls outfw/
bed0_110_G21-bed0_005_000.bin  klipper_mcu  mcu0_120_G32-mcu0_005_000.bin  noz0_120_G30-noz0_008_000.bin
```

**Source:** https://github.com/cryoz/K1_tenso_manual/blob/main/README_ENG.md

# Reference

- https://github.com/cryoz/K1_Series_Klipper 

- https://github.com/xand3r40r93/CR4CU220812S11/blob/v1.2.9.15/usr/share/klipper/src/configs/%E4%B8%B2%E5%8F%A3%E5%8D%87%E7%BA%A7MCU%E5%9B%BA%E4%BB%B6.md

- https://github.com/cryoz/K1_tenso_manual/blob/main/README_ENG.md

# Install Docker

## Ubuntu 24.04

This is easy as its in the default packages:

```
sudo apt install docker.io
```

**Source:** https://linuxconfig.org/quick-docker-installation-on-ubuntu-24-04

Ubuntu 22.04 and earlier

```
sudo true
sudo apt-get update
sudo apt-get -y install ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-compose docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
