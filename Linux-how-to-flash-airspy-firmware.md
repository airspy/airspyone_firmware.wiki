###Flash airspy firmware with USB firmware mode

####Prerequisites to build & install host tools in order to use host tools & flash firmware:

* See https://github.com/airspy/host/blob/master/README.md

###Flash airspy firmware

* 1. Connect AirSpy with USB to your computer
* 2. Open a shell and type following commands:

```
cd ~
airspy_spiflash -w ./airspy_fw/airspy_rom_to_ram/airspy_rom_to_ram.bin
```
* 3. Disconnect AirSpy from USB computer
* 4. Connect AirSpy with USB to your computer, now you can use your favorite software

###Flash airspy firmware with USB DFU/Recovery mode

####Prerequisites to flash firmware with USB DFU:

```
cd ~
git clone git://gitorious.org/dfu-util/dfu-util.git
cd dfu-util
./autogen.sh
./configure
make
sudo make install
```

####Flash airspy firmware with USB DFU

To flash firmware (from `airspy_fw/airspy_rom_to_ram/airspy_rom_to_ram.bin`) with DFU:
* 1. Disconnect AirSpy from USB computer
* 2. Open AirSpy case and Set Jumper on `P5` to position `1-2` (Boot USB0)
* 3. Connect AirSpy with USB to your computer
* 4. Open a shell and type following commands:

```
cd ~/airspy_fw/airspy_rom_to_ram/
cp airspy_rom_to_ram.bin airspy_rom_to_ram.dfu
/usr/local/bin/dfu-suffix --pid=0x000c --vid=0x1fc9 --did=0x0 -s 0 -a airspy_rom_to_ram.dfu
echo "0000000: da ff {blocksL} {blocksH} {hash0} {hash1} {hash2} {hash3}" | xxd -g1 -r > header.bin
cat header.bin airspy_rom_to_ram.dfu > airspy.dfu
/usr/local/bin/dfu-util -l
/usr/local/bin/dfu-util -d 1fc9:000c -a 0 -D airspy.dfu
```

* 5. Disconnect AirSpy from USB computer
* 6. Set Jumper on `P5` to position `2-3` (Boot SPIFI) then close the AirSpy case
* 7. Connect AirSpy with USB to your computer, now you can use your favorite software
