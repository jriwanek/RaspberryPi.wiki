### 16: OTP_CONTROL_ROW

| Bits |                Name                 | Description | Details |
| ---: | :---------------------------------- | :---------- | :------ |
| 0-7  | OTP_JTAG_DEBUG_KEY_PARITY_START_BIT |             | Normally one of 0x00, 0x24 or 0x6c
| 8-15 | OTP_VPU_CACHE_KEY_PARITY_START_BIT  |             | Usually 0x28
|  16  | OTP_JTAG_DISABLE_BIT                |             |
|  17  | OTP_JTAG_DISABLE_REDUNDANT_BIT      |             |
|  18  | OTP_MACROVISION_START_BIT           |             |
|  20  | OTP_MACROVISION_REDUNDANT_START_BIT |             |
|  22  | OTP_DECRYPTION_ENABLE_FOR_DEBUG     |             |
|  24  | OTP_ARM_DISABLE_BIT                 |             |
|  25  | OTP_ARM_DISABLE_REDUNDANT_BIT       |             |

### 17: OTP_BOOT_ROM_ROW

| Bits |                Name                 | Description | Details |
| ---: | :---------------------------------- | :---------- | :------ |
| 0    |                                     | Gordon says the pi won’t boot with this set |
| 1    |                                     | sets the oscillator frequency to 19.2MHz | 
| 2    |                                     | Gordon says the pi won’t boot with this set |
| 3    |                                     | enables pull ups on the SDIO pins |
| 19   |                                     | enabled GPIO bootmode |
| 20   |                                     | sets the bank to check for GPIO bootmode | 0 = Low (22-26), 1 = High(39-43)? |
| 21   |                                     | enabled booting from SD card |
| 22   |                                     | sets the bank to boot from | 0 = Low (22-26), 1 = High(39-43)? |
| 25   |                                     | Unknown, but set on CM3 | Set by program_emmc_boot=1? |
| 28   |                                     | enables USB device booting |
| 29   |                                     | enables USB host booting (Ethernet and Mass Storage) | Set by program_usb_boot_mode=1 |

### 18: OTP_BOOT_ROM_ROW_REDUNDANT
Copy of 17

### 19-22: OTP_BOOT_SIGNING_KEY
Always 0xffffffff, Details otherwise unknown

### 23-26: OTP_BOOT_SIGNING_KEY_REDUNDANT
Always 0xffffffff, Details otherwise unknown

### 27: OTP_BOOT_SIGNING_PARITY_ROW
|   Value    |    Models    |
| :--------: | ------------ |
| ???        | 1B 1.0       |
| ???        | 1A 2.0       |
| ???        | 1B 2.0       |
| ???        | 1A+          |
| 0x00005050 | 1B+ & 2B 1.1 |
| ???        | CM1          |
| ???        | Zero 1.2     |
| 0x00000000 | Zero 1.3     |
| ???        | Zero W       |
| ???        | Zero WH      |
| ???        | 2B 1.0       |
| 0x00007373 | 2B 1.2       |
| 0x00002727 | 3B & CM3     |
| ???        | CM3L         |
| ???        | 3A+          |
| 0x00001f1f | 3B+          |

### 28: Serial
Serial Number of the Pi

### 29: ~Serial
Serial Number of the Pi with all bits inverted

### 30: Board Revision
Revision information about the board

### 31: Batch Number
Batch number of the board (Not seen used in the wild)

### 32: Overclock Protection
Set bit 31 to prevent potentially dangerous overclocking which can set the warranty bit

### 36-43: Customer OTP
Region of the OTP open to the end user

### 44-45: License Keys
Appears to be License keys for the NEC Varient of the CM3

### 64: User Programmed MAC (Rightmost)
| Bits  |                Name                 | Description | Details |
| ----: | :---------------------------------- | :---------- | :------ |
| 0-7   |                                     | Octet 4     |         |
| 8-15  |                                     | Octet 5     |         |

### 65: User Programmed MAC (Leftmost)
| Bits  |                Name                 | Description | Details |
| ----: | :---------------------------------- | :---------- | :------ |
| 0-7   |                                     | Octet 0     |         |
| 8-15  |                                     | Octet 1     |         |
| 16-23 |                                     | Octet 2     |         |
| 24-31 |                                     | Octet 3     |         |

### 66: OTP_BOOT_EXTRAS_ROW

| Bits |                Name                 | Description | Details |
| ---: | :---------------------------------- | :---------- | :------ |
| 0-6  | | gpio for ETH CLK output pin | 
| 7    | | enable ETH_CLK output | 
| 8-14 | | gpio for LAN_RUN output pin | 
| 15   | | enable LAN_RUN output | 
| 24   | | Extend USB HUB timeout parameter | Set by program_usb_boot_timeout=1, 0 = 2 Seconds, 1 = 5 Seconds |
| 25   | | ETH_CLK frequency | 0 = 25MHz, 1 = 24MHz |
