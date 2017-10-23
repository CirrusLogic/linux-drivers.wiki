Drivers for the Wolfson Microelectronics SoC codecs are supported by our "Arizona" drivers. We upstream all the driver support to the mainline Linux kernel but we also maintain backport branches to a selection of older kernel versions that are in very common use. The backport branches will also contain the latest code which may not have made it into the mainline Linux kernel yet.

## Backport branches
Backport branch names are in the format vX.Y-arizona, where X.Y is the base Linux kernel version for this branch. The branch contains *only* the patches for our codecs and any critical bugfixes or backported kernel patches that are required, so they should merge cleanly into any kernel tree from the same kernel version.

| Branch | Status
| :------ | :------
|__v3.18-arizona__|__Maintenance__
|v3.10-arizona|Obsolete
|v3.4-arizona|Obsolete

## Supported codecs

Codec | Supported in mainline Linux from | Supported on backport branches
:------ | :--------- | :-----------------
[WM5102S](https://www.cirrus.com/products/wm5102s/)|3.6|__v3.18-arizona__<br>v3.10-arizona
[WM5102](https://www.cirrus.com/products/wm5102/)|3.6|__v3.18-arizona__<br>v3.10-arizona
WM8280|4.1 (use wm5110 driver)|__v3.18-arizona__<br>v3.10-arizona
[WM8281](https://www.cirrus.com/products/wm8281/)|4.1 (use wm5110 driver)|__v3.18-arizona__<br>v3.10-arizona
[WM8998](https://www.cirrus.com/products/wm8998/)|4.4|__v3.18-arizona__<br>v3.10-arizona
[CS47L24](https://www.cirrus.com/products/cs47l24/)|4.5|__v3.18-arizona__<br>v3.10-arizona
