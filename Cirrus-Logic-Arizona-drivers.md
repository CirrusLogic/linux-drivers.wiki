Drivers for the Wolfson Microelectronics SoC codecs are supported by our "Arizona" drivers. We upstream all the driver support to the mainline Linux kernel but we also maintain backport branches to a selection of older kernel versions that are in very common use. The backport branches will also contain the latest code which may not have made it into the mainline Linux kernel yet.

*** Backport branches
Backport branch names are in the format vX.Y-arizona, where X.Y is the base Linux kernel version for this branch. The branch contains *only* the patches for our codecs and any critical bugfixes or backported kernel patches that are required, so they should merge cleanly into any kernel tree from the same kernel version.

| Branch | Status
| :------ | :------
|v3.4-arizona|Maintenance only
|v3.10-arizona|Active
|v3.14-arizona|Inactive, obsolescent, no plans to continue support
|v3.18-arizona|Active

*** Supported codecs

Codec | Supported in mainline Linux from | Supported on backport branches
:------ | :--------- | :-----------------
[WM5102S](http://www.cirrus.com/en/products/wm5102s.html)|3.6|__v3.18-arizona__<br>__v3.10-arizona__<br>v3.14-arizona<br>v3.4-arizona
[WM5102](http://www.cirrus.com/en/products/wm5102.html)|3.6|__v3.18-arizona__<br>__v3.10-arizona__<br>v3.14-arizona<br>v3.4-arizona
WM8280|4.1 (use wm5110 driver)|__v3.18-arizona__<br>__v3.10-arizona__<br>v3.14-arizona<br>v3.4-arizona
[WM8281](http://www.cirrus.com/en/products/wm8281.html)|4.1 (use wm5110 driver)|__v3.18-arizona__<br>__v3.10-arizona__<br>v3.14-arizona<br>v3.4-arizona
WM8997|3.12|__v3.18-arizona__<br>__v3.10-arizona__<br>v3.14-arizona<br>v3.4-arizona
[WM8998](http://www.cirrus.com/en/products/wm8998.html)|pending|__v3.18-arizona__<br>__v3.10-arizona__<br>v3.14-arizona<br>v3.4-arizona
CS47L24|pending|__v3.18-arizona__<br>__v3.10-arizona__<br>v3.14-arizona<br>v3.4-arizona
