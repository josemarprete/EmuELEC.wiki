**English** | [Português (Brasil)](Instalação-PT-BR)

# How to install

Check first that your box has a [supported chip](Supported-Devices).

## 1. Download
Get the image from the [releases page](https://github.com/josemarprete/EmuELEC-amlogic-no/releases):

| Image | Use it for |
| --- | --- |
| `Generic` | **TV boxes** |
| `Khadas_VIM1S` | Khadas VIM1S |
| `Khadas_VIM4` | Khadas VIM4 |
| `Odroid_C4` | Odroid C4 |
| `Odroid_N2` | Odroid N2 / N2+ |
| `Radxa_Zero` | Radxa Zero |
| `Radxa_Zero2` | Radxa Zero 2 |
| `Alta` | Libre Computer Alta |
| `Solitude` | Libre Computer Solitude |

## 2. Write the image
Use a fast SD card or USB drive of at least 8 GB. Write the `.img.gz` file with [Raspberry Pi Imager](https://www.raspberrypi.com/software/) or a similar program. This erases the card or drive.

## 3. Choose the device tree (`Generic` image only)
Skip this step if you use the image of a specific board.

1. Open the `EMUELEC` partition on your computer.
2. In the `device_trees` folder, find the file for your box. The start of the name is the chip family:

| Chip | Files starting with |
| --- | --- |
| S905X2 / S905Y2 | `g12a_` |
| S922X / A311D | `g12b_` |
| S905X3 / S905D3 | `sm1_` |
| S905X4 | `sc2_` |
| S905Y4 / S905W2 | `s4_` |
| S928X | `s5_` |
| A311D2 | `t7_` |

3. Match the **real** amount of RAM (`2g`, `4g`). If your box has gigabit Ethernet and there is a `1gbit` file, use that one. If there is a file with the name of your box, use it.
4. Copy the file to the root of the partition and rename it to `dtb.img`.

Windows may hide file extensions and turn the name into `dtb.img.img`. Turn on **File name extensions** in File Explorer to check.

**Do not use a device tree from another version or another distribution.**

If you don't know your chip, run this in a terminal app on Android: `cat /proc/device-tree/amlogic-dt-id`

## 4. First boot
1. Put the card or drive in the box.
2. The first time, the box has to be told to start from it. Hold the **reset** button while you connect the power. It is often hidden inside the AV jack or under the box, so use a toothpick. If there is no button, use an Android app such as Reboot to LibreELEC, or run `reboot update` in a terminal app.
3. Wait while the system resizes itself and restarts. This can take several minutes on slow cards.
4. Set up your controller when asked.

**Black screen?** Try another device tree file. **Android starts instead?** Check that the image was written correctly and that the reset button was pressed.

## 5. Add your games
Copy your games to the folder of each system on the `EEROMS` partition. See [supported platforms and folders](Supported-Platforms-And--Correct-Rom-Path) and [BIOS files](Bios). Systems with an empty folder stay hidden.

`EEROMS` is formatted as exFAT. To use another filesystem, create a file named `ee_fstype` on the `EMUELEC` partition **before the first boot**, containing `vfat`, `ntfs`, `ext4`, `exfat`, or `no` for no separate partition.

## Device tree files in the Generic image

* `g12a_s905x2_2g.dtb`
* `g12a_s905x2_2g_1gbit.dtb`
* `g12a_s905x2_4g.dtb`
* `g12a_s905x2_4g_1gbit.dtb`
* `g12a_s905x2_beelink_gt1_mini.dtb`
* `g12a_s905x2_beelink_gt_mini_a.dtb`
* `g12a_s905y2_2g.dtb`
* `g12a_s905y2_4g.dtb`
* `g12a_s905y2_radxa_zero.dtb`
* `g12b_a311d_khadas_vim3.dtb`
* `g12b_a311d_libre_computer_alta.dtb`
* `g12b_a311d_radxa_zero2.dtb`
* `g12b_bananapi_m2s.dtb`
* `g12b_s922x_beelink_gs_king_x.dtb`
* `g12b_s922x_beelink_gs_king_x_rev_a.dtb`
* `g12b_s922x_beelink_gt_king.dtb`
* `g12b_s922x_beelink_gt_king_rev_a.dtb`
* `g12b_s922x_minix_u22xj.dtb`
* `g12b_s922x_minix_u22xj_max.dtb`
* `g12b_s922x_minix_u22xj_max_rev_a.dtb`
* `g12b_s922x_odroid_n2.dtb`
* `g12b_s922x_odroid_n2plus.dtb`
* `g12b_s922x_odroid_n2plus_rev_c.dtb`
* `g12b_s922x_ugoos_am6.dtb`
* `g12b_s922x_ugoos_am6_rev_a_2g.dtb`
* `g12b_s922x_ugoos_am6_rev_a_4g.dtb`
* `g12b_s922x_ugoos_am6b.dtb`
* `g12b_s922x_ugoos_am6b_rev_a_2g.dtb`
* `g12b_s922x_ugoos_am6b_rev_a_4g.dtb`
* `s4_s905w2_2g.dtb`
* `s4_s905w2_4g.dtb`
* `s4_s905y4_2g.dtb`
* `s4_s905y4_4g.dtb`
* `s4_s905y4_buzztv_hd5.dtb`
* `s4_s905y4_khadas_vim1s.dtb`
* `s5_s928x_minix_u8k_ultra.dtb`
* `s5_s928x_tencent_aurora_5x.dtb`
* `s5_s928x_ugoos_am8.dtb`
* `s5_s928x_ugoos_sk1_8g.dtb`
* `s5_s928x_x96_x10.dtb`
* `sc2_s905x4_2g.dtb`
* `sc2_s905x4_2g_1gbit.dtb`
* `sc2_s905x4_4g.dtb`
* `sc2_s905x4_4g_1gbit.dtb`
* `sc2_s905x4_buzztv_u5_4g_1gbit.dtb`
* `sc2_s905x4_buzztv_x5.dtb`
* `sc2_s905x4_sei_smb_280.dtb`
* `sc2_s905x4_ugoos_am7.dtb`
* `sc2_s905x4_ugoos_x4.dtb`
* `sm1_s905d3_khadas_vim3l.dtb`
* `sm1_s905d3_libre_computer_solitude.dtb`
* `sm1_s905x3_2g.dtb`
* `sm1_s905x3_2g_1gbit.dtb`
* `sm1_s905x3_4g.dtb`
* `sm1_s905x3_4g_1gbit.dtb`
* `sm1_s905x3_bananapi_m2pro.dtb`
* `sm1_s905x3_bananapi_m5.dtb`
* `sm1_s905x3_beelink_gt1mini2.dtb`
* `sm1_s905x3_odroid_c4.dtb`
* `t7_a311d2_beelink_gt_king_ii.dtb`
* `t7_a311d2_khadas_vim4.dtb`
