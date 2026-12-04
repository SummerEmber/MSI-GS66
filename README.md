# Hackintosh OpenCore EFI for MSI GS66
## Specifications
```
Model              MSI GS66 Stealth 10SE
CPU                Intel Core i7-10750H
Memory             16GB DDR4 2933MHz
Graphics           Intel UHD Graphics 630
Audio              Realtek ALC298
Wi-Fi              Intel AX201
Storage            Intel 760P 512GB
Monitor            FHD 1920x1080 240Hz
BIOS Verison       E16V1IMS.112
macOS Version      Tahoe 26.7.3
OpenCore Version   1.0.8
```
## Important Settings for config.plist
1. New `PlatformInfo` needs to be regenerated.

## BIOS Settings
Enter Advanced BIOS Mode: Right Ctrl + Right Shift + Left Alt + F2
### Advanced
```
Intel Virtualization Technology [Enabled]
VT-d [Enabled]
MSI VGA MODE [MS-Hybrid MODE]
Power & Performance - CPU - CFG Lock Configuration - CFG Lock [Disabled]
USB Configuration - Legacy USB Support [Disabled]
CSM Configuration - CSM Support [Disabled]
```
