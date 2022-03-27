Note: Where provided, region names are taken from the broadcom GPU code release and may not reflect current or even correct names for the Pi.

### 16: OTP_CONTROL_ROW
| Bits  |                Name                 | Description | Details |
| ----: | :---------------------------------- | :---------- | :------ |
| 24-31 | OTP_JTAG_DEBUG_KEY_PARITY_START_BIT |             | Seen: 0x24, 0x64, 0x6c
| 16-23 | OTP_VPU_CACHE_KEY_PARITY_START_BIT  |             | Seen: 0x28
|  15   | OTP_JTAG_DISABLE_BIT                |             |
|  14   | OTP_JTAG_DISABLE_REDUNDANT_BIT      |             |
|  13   | OTP_MACROVISION_START_BIT           |             |
|  12   | Unknown                             |             | Possibly continuation of 13?
|  11   | OTP_MACROVISION_REDUNDANT_START_BIT |             |
|  10   | Unknown                             |             | Possibly continuation of 11?
|   9   | OTP_DECRYPTION_ENABLE_FOR_DEBUG     |             |
|   8   | Unknown                             |             |
|   7   | OTP_ARM_DISABLE_BIT                 |             |
|   6   | OTP_ARM_DISABLE_REDUNDANT_BIT       |             |
|  5-0  | Unknown/Unused                      |             |

### 17: OTP_BOOT_ROM_ROW
| Bits  |                Name                 | Description | Details |
| ----: | :---------------------------------- | :---------- | :------ |
| 0     |                                     | [Possibly mandatory boot signature check](https://github.com/raspberrypi/firmware/issues/974#issuecomment-486843121) |  [Gordon says the pi won’t boot with this set](https://github.com/raspberrypi/firmware/issues/974#issuecomment-383533976) |
| 1     |                                     | [sets the oscillator frequency to 19.2MHz](https://github.com/raspberrypi/firmware/issues/974#issuecomment-381533379) | 
| 2     |                                     |             | [Gordon says the pi won’t boot with this set](https://github.com/raspberrypi/firmware/issues/974#issuecomment-383533976) |
| 3     |                                     | [enables pull ups on the SDIO pins](https://github.com/raspberrypi/firmware/issues/974#issuecomment-381533379) |
| 4     |                                     |             | Set on Pi4 |
| 5     |                                     | [Possibly NAND (SMI) boot](https://github.com/raspberrypi/firmware/issues/974#issuecomment-486597624)            | Set on Pi4  |
| 6     |                                     | [Possibly ExFat Boot](https://github.com/raspberrypi/firmware/issues/974#issuecomment-489360736) |  |
| 7     |                                     |             | Set on Pi4 |
| 8     |                                     | [Possibly SMI data bus width](https://github.com/raspberrypi/firmware/issues/974#issuecomment-486597624)            | (0: 8-bit, 1: 16-bit) |
| 9-10  |                                     | [Possibly SMI bus timingsfor SETUP, HOLD and PACE](https://github.com/raspberrypi/firmware/issues/974#issuecomment-486597624)            |  (0: 1 cycle, 1: 2 cycles, 2: 3 cycles, 3: 10 cycles); the STROBE is always twice as much, except it never takes more than 10 cycles |
| 19    |                                     | [enables GPIO bootmode](https://github.com/raspberrypi/firmware/issues/974#issuecomment-381533379) | `program_gpio_bootmode=1` for Low bank, `program_gpio_bootmode=2` for High bank, High bank on anything other than a Compute Module is a bad idea.
| 20    |                                     | [sets the bank to check for GPIO bootmode](https://github.com/raspberrypi/firmware/issues/974#issuecomment-381533379) | 0 = Low (22-26), 1 = High(39-43)? `program_gpio_bootmode=`
| 21    |                                     | [enables booting from SD card](https://github.com/raspberrypi/firmware/issues/974#issuecomment-381533379) |
| 22    |                                     | [sets the bank to boot from (SD Card)](https://github.com/raspberrypi/firmware/issues/974#issuecomment-381533379) | 0 = 47-53, 1 = 22-27
| 23    |                                     |             | Unknown |
| 25    |                                     | [Unknown](https://github.com/raspberrypi/firmware/issues/974#issuecomment-383513758) | Set on CM3, Set by `program_emmc_boot=1`? |
| 27    |                                     | [BSC slave boot](https://github.com/raspberrypi/firmware/issues/974#issuecomment-486597624)            |  on GPIO18-19 |
| 28    |                                     | [enables USB device booting](https://github.com/raspberrypi/firmware/issues/974#issuecomment-381533379) |
| 29    |                                     | [enables USB host booting](https://github.com/raspberrypi/firmware/issues/974#issuecomment-381533379) | (Ethernet and USB Mass Storage), Set by `program_usb_boot_mode=1` |
| 30-31 |                                     | [SPI boot](https://github.com/raspberrypi/firmware/issues/974#issuecomment-486597624)            | (00: disabled, 01: enabled on GPIO7-11, other values probably select different GPIOs for SPI, but those are unusable) |

* Several other bits are for unusable bootcode functionality
* SPI Boot not yet implemented
* NAND Boot not yet implemented

### 18: OTP_BOOT_ROM_ROW_REDUNDANT
* Copy of 17

### 19-22: OTP_BOOT_SIGNING_KEY
* Always displayed as `0xffffffff`by `vcgencmd otp_dump`, will give other values if prodded on bare metal access
* Values so far have been shared between models based on contents of 27.
* Details otherwise unknown

### 23-26: OTP_BOOT_SIGNING_KEY_REDUNDANT
* Copy of 19-22

### 27: OTP_BOOT_SIGNING_PARITY_ROW
|   Value    |    Models                                   |
| :--------: | ------------------------------------------- |
| 0x0000c2c2 | 1B 1.0, 1A 2.0 1B 2.0, A+ 1.1, 1B+ 1.2, CM1 |
| 0x00005050 | 1B+ 1.2, 2B 1.1, Zero W, Zero WH            |
| ???        | Zero 1.2                                    |
| 0x00000000 | Zero 1.3                                    |
| ???        | 2B 1.0                                      |
| 0x00007373 | 2B 1.2                                      |
| 0x00002727 | 3B, CM3, CM3L                               |
| ???        | CM3+                                        |
| 0x00001f1f | 3A+ & 3B+                                   |
| 0x00005d5d | 4B                                          |

### 28: Serial
* Serial Number of the Pi
* Set by `program_serial_number` & `program_serial_random`

### 29: ~Serial
* Serial Number of the Pi with all bits inverted

### 30: Board Revision
| Bits  |                Name                 | Description | Details |
| ----: | :---------------------------------- | :---------- | :------ |
| 31    |                                     | Overvoltage | 0: Allowed, 1: Disallowed |
| 30    |                                     | OTP Program | 0: Allowed, 1: Disallowed |
| 29    |                                     | OTP Read    | 0: Allowed, 1: Disallowed |
| 25    |                                     | Warranty    | 0: Intact, 1: Void |
| 23    |                                     | New Flag    | 0: Old-style Revision, 1: New-style Revision |
* Revision information about the board
* Set with `program_board_rev=<Number>`

### 31: Batch Number
* Batch number of the board (Not seen used in the wild)
* Set with `program_batch_num=<Number>`

### 32: Overclock Protection
* Set bit 31 to prevent potentially dangerous overclocking which can set the warranty bit
* Set with `never_over_voltage=1`

### 33: Board Revision Extended
| Bits  |                Name                 | Description | Details |
| ----: | :---------------------------------- | :---------- | :------ |
| 31    |                                     | Compute Module has an EMMC module fitted | 0: No, 1: Yes |
| 30    |                                     | Compute Module has a WiFi module fitted | 0: No, 1: Yes |
| 0-7   |                                     | The default keyboard country code used by piwiz | CM400 Only |

### 36-43: Customer OTP
* Region of the OTP open to the end user

### 45-46: License Keys
* 45: MPEG2
* 46: WVC-1

### 47-55: Signed Boot
* Reserved for signed-boot on Compute Module 4

### 64: User Programmed MAC (Rightmost)
| Bits  |                Name                 | Description | Details |
| ----: | :---------------------------------- | :---------- | :------ |
| 24-31 |                                     | Octet 4     |         |
| 16-23 |                                     | Octet 5     |         |

### 65: User Programmed MAC (Leftmost)
| Bits  |                Name                 | Description | Details |
| ----: | :---------------------------------- | :---------- | :------ |
| 24-31 |                                     | Octet 0     |         |
| 16-23 |                                     | Octet 1     |         |
| 8-15  |                                     | Octet 2     |         |
| 0-7   |                                     | Octet 3     |         |

* Set 64 and 65 with `program_mac_address=<11:22:33:44:55:66>` (Change Accordingly)
* Raspberry Pi Foundations OUI is `B8:27:EB`

### 66: OTP_BOOT_EXTRAS_ROW

| Bits |                Name                 | Description | Details |
| ---: | :---------------------------------- | :---------- | :------ |
| 0-6  | | gpio for ETH CLK output pin | 
| 7    | | enable ETH_CLK output | 
| 8-14 | | gpio for LAN_RUN output pin | 
| 15   | | enable LAN_RUN output | 
| 24   | | Extend USB HUB timeout parameter | Set by `program_usb_boot_timeout=1`, 0 = 2 Seconds, 1 = 5 Seconds |
| 25   | | ETH_CLK frequency | 0 = 25MHz, 1 = 24MHz |
