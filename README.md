# unraid-r8125-r8152-driver
Unraid plugins with Realtek's out-of-tree Linux drivers for Realtek network chips

Driver source: Realtek's [PCIe drivers](https://www.realtek.com/Download/List?cate_id=584) (r8125, r8126, r8127, r8168) and [USB driver](https://www.realtek.com/Download/List?cate_id=585) (r8152)

## Plugins in this repo

Install a plugin in **Plugins > Install Plugin** with its URL, then reboot. Each plugin downloads the driver package for the running kernel from this repo's releases (the release tag is the output of `uname -r`).

| Plugin | For | Minimum Unraid | Install URL |
|---|---|---|---|
| r8125 | RTL8125 2.5GbE, PCIe | 6.11.5 | `https://raw.githubusercontent.com/jinlife/unraid-r8125-r8152-driver/main/unraid-r8125.plg` |
| r8126 | RTL8126 5GbE, PCIe | 6.12.10 | `https://raw.githubusercontent.com/jinlife/unraid-r8125-r8152-driver/main/unraid-r8126.plg` |
| r8127 | RTL8127 10GbE, PCIe | 6.12.10 | `https://raw.githubusercontent.com/jinlife/unraid-r8125-r8152-driver/main/unraid-r8127.plg` |
| r8152 | RTL8152, RTL8153, RTL8156 and RTL8157 USB adapters | 6.11.5 | `https://raw.githubusercontent.com/jinlife/unraid-r8125-r8152-driver/main/unraid-r8152.plg` |
| r8168 | RTL8168/RTL8111 1GbE, PCIe | 6.11.5 | `https://raw.githubusercontent.com/jinlife/unraid-r8125-r8152-driver/main/unraid-r8168.plg` |

The releases have no r8127 package yet, so installing the r8127 plugin fails at the download step.

The PCIe plugins blacklist the in-kernel `r8169` driver, and the r8152 plugin blacklists `cdc_ether`, `cdc_mbim`, `cdc_ncm` and `r8153_ecm`. To go back to the in-kernel drivers, remove the plugins and reboot.

r8125 has enabled multiple queue and disabled ASPM.
