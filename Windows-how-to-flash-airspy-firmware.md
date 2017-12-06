### Flash airspy firmware with USB firmware mode

To flash firmware (from `airspy_fw/airspy_rom_to_ram/airspy_rom_to_ram.bin`) with USB firmware:
* 1. Connect AirSpy with USB to your computer
* 2. Launch `airspy_fw/airspy_rom_to_ram/usbprog_airspy/airspy_spiflash.bat`
* 3. Disconnect AirSpy from USB computer
* 4. Connect AirSpy with USB to your computer, now you can use your favorite software

### Flash airspy firmware with USB DFU/Recovery mode

To flash firmware (from `airspy_fw/airspy_rom_to_ram/airspy_rom_to_ram.bin`) with DFU:
* 1. Disconnect AirSpy from USB computer
* 2. Open AirSpy case and Set Jumper on `P5` to position `1-2` (Boot USB0)
* 3. Connect AirSpy with USB to your computer
* 4. Download & Install USB DFU drivers from
 http://www.lpcware.com/system/files/lpc18xx_43xx_winusb_drivers_v1.00_0.zip
* 5. Launch airspy_fw/airspy_rom_to_ram/dfuprog_airspy/dfuprog_airspy.bat
  * If an error happens disconnect the USB and reconnect it on an other USB port and retry this step
  * Avoid USB 3.0 port and try a USB 2.0 Hub if you have problems.
* 6. Disconnect AirSpy from USB computer
* 7. Set Jumper on `P5` to position `2-3` (Boot SPIFI) then close the AirSpy case
* 8. Connect AirSpy with USB to your computer, now you can use your favorite software
