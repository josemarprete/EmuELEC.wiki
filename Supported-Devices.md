# Supported devices

## TV boxes
The `Generic` image is for boxes with these chips: **S905X2, S905Y2, S905X3, S905X4, S905Y4, S905W2, S922X and S928X**.

It was tested on:

| Chip | Box |
| --- | --- |
| S905Y4 | Tanix KP1, Izy Play 4K, Hako Pro |
| S905W2 | Aquário STV 3000 Plus |
| S905X2 | Super Console X2 Pro, Mecool KM9 |
| S905X3 | T95 Max Plus, H96 Max X3, Vontar X3 |
| S905X4 | Tanix X4 |
| S922X | Beelink GT King |
| S928X | H96 Max M12 (`s5_s928x_ugoos_sk1_8g.dtb`) |

Other boxes with these chips should work too. You may need to try more than one device tree file.

## Boards
These images come from the same build but have not been tested:

| Image | Board |
| --- | --- |
| `Khadas_VIM1S` | Khadas VIM1S |
| `Khadas_VIM4` | Khadas VIM4 |
| `Odroid_C4` | Odroid C4 |
| `Odroid_N2` | Odroid N2 / N2+ |
| `Radxa_Zero` | Radxa Zero |
| `Radxa_Zero2` | Radxa Zero 2 |
| `Alta` | Libre Computer Alta |
| `Solitude` | Libre Computer Solitude |

## Not supported
* Amlogic S905, S905X, S905W, S905D and S912. The [official EmuELEC releases](https://github.com/EmuELEC/EmuELEC/releases) have images for some of them.
* Chips from other makers, such as Rockchip and Allwinner. This includes the Odroid Go Advance and GameForce handhelds.

## Before you buy a box
* Get at least 2 GB of RAM. 1 GB causes problems with many emulators.
* Cheap boxes often use the same name for models with different chips, and some report more RAM than they have. Check the real chip and RAM.
* Some boxes have a locked bootloader and cannot start from a card or USB drive.

## No pre-made images with games
EmuELEC is free. Cards, images or boxes sold with EmuELEC and games are not supported here.
