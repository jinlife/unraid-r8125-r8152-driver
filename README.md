# unraid-r8125-r8152-driver
realtek r8125 and r8152 linux drivers

Download from [r8125](https://www.realtek.com/Download/List?cate_id=584) and [r8152](https://www.realtek.com/Download/List?cate_id=585)

r8125 has enabled multiple queue and disabled ASPM.

## ASPM (PCIe power saving)

The r8125, r8126 and r8127 drivers here are built with `CONFIG_ASPM = n` in `src/Makefile` (Realtek's own r8125 and r8126 releases use `y`). With that default, the driver asks the kernel to turn ASPM off for the network card's PCIe link when it loads. It was turned off in commit 965ecc4 because ASPM gave low throughput on some systems. A PCIe link that never enters a low-power state can keep the CPU package out of its deeper C-states, so idle power use can be higher.

`CONFIG_ASPM` only sets the default of the driver's `aspm` option, so ASPM can be turned back on without rebuilding the driver:

1. Go to **Tools > System Drivers**, find `r8125`, click the edit icon in the "Modprobe.d config file" column, enter `options r8125 aspm=1` and save. This writes `/boot/config/modprobe.d/r8125.conf`.
2. Reboot.
3. Check that the driver read the option (use your interface name instead of `eth0`): `grep aspm /proc/net/r8125/eth0/debug/driver_var` shows `aspm` followed by `0x1` when ASPM is allowed and `0x0` when it is not.
4. Check the link, for the card and for the port above it (`lspci -tv` shows the tree; replace `0a:00.0` with the address from `lspci | grep -i ethernet`): `lspci -vv -s 0a:00.0 | grep -E 'LnkCap:|LnkCtl:'`. `LnkCtl: ASPM L1 Enabled` (or `L0s L1 Enabled`) on both ends means the link uses ASPM. With the default kernel ASPM policy Linux keeps what the BIOS set up, so if both still show `ASPM Disabled`, look for an ASPM setting in the BIOS. If the port's `LnkCap` says `ASPM not supported`, the link cannot use ASPM.
5. Test throughput in both directions (`iperf3 -c <server>` and `iperf3 -c <server> -R`) and watch the system log for `Transmit timeout`. Some users report much lower speed in one direction with ASPM on.

To undo it, click the trash icon next to `r8125` in **Tools > System Drivers** and reboot.

For r8126 and r8127 use `options r8126 aspm=1` or `options r8127 aspm=1` and `/proc/net/r8126/...` or `/proc/net/r8127/...`. These two drivers keep L0s off even with `aspm=1`.
