Cirrus provides Linux drivers for a wide range of its products in Linux and works to include these drivers in the standard Linux kernel in order to reduce integration and maintenance costs for users. These drivers use the standard Linux subsystems for the functionality provided by the Cirrus devices, where no standard framework exists Cirrus has contributed frameworks to the kernel. Since standard APIs are used these drivers will work with any processor with Linux support.

The latest versions of our drivers are available from this web site, please see below for details.

##Audio CODECs
The audio functionality of our devices is supported by the ASoC framework within [ALSA](http://alsa-project.org/). Older Wolfson devices are fully merged into the Linux kernel and are community-maintained.

Updates and drivers not yet merged into the standard Linux kernel are available from our ASoC repository. We provide these based on Linux v3.4 and v3.10 kernels.

##Supported devices
This table lists currently supported devices. Where drivers have been merged into to the standard kernel the earliest version where the driver appears is also listed. Where latest updates are available from this website that have not yet been merged into the mainline Linux kernel this is noted.

Some additional devices such as ADC or DAC only variants may also be supportable using these drivers.

|  Product  | Subsystem | kernel.org from | Notes
| :---------| :-------- | :-------------- | :-----------------------------
| [CS35L32](http://www.cirrus.com/en/products/cs35l32.html) | Audio | 3.18
| [CS4265](http://www.cirrus.com/en/products/cs4265.html) | Audio | 3.17
| [CS4270](http://www.cirrus.com/en/products/cs4270.html) | Audio | 2.6.24
| [CS4271](http://www.cirrus.com/en/products/cs4271.html) | Audio | 2.6.39
| [CS42L51](http://www.cirrus.com/en/products/cs42l51.html) | Audio | 2.6.36
| [CS42L52](http://www.cirrus.com/en/products/cs42l52.html) | Audio | 3.5
| [CS42L56](http://www.cirrus.com/en/products/cs42l56.html) | Audio | 3.16
| [CS42L73](http://www.cirrus.com/en/products/cs42l73.html) | Audio | 3.3
| [CS42448](http://www.cirrus.com/en/products/cs42448.html) | Audio | 3.15 | Supported by cs42xx8.c & .h
| [CS42888](http://www.cirrus.com/en/products/cs42888.html) | Audio | 3.15 | Supported by cs42xx8.c & .h
| [CS4349](http://www.cirrus.com/en/products/cs4349.html) | Audio | 4.3
| [CS47L24](http://www.cirrus.com/en/products/cs42l73.html) | Audio | - | Latest unmerged updates available against v3.4 and v3.10. See largo.c & h
| CS47L35 | Audio | - | Latest unmerged updates available against v3.14. See marley.c & h
| [WM1811](https://www.cirrus.com/en/products/wm1811.html) | Audio | 3.2 | Register compatible with WM8994, supported by same driver
|[WM2000](http://www.cirrus.com/en/products/eol/detail/EOL386.html) | Audio | 2.6.34
| [WM2200](http://www.cirrus.com/en/products/eol/detail/EOL387.html) | Audio | 3.4
| WM5100 | Audio | 3.2
| [WM5102](http://www.cirrus.com/en/products/wm5102.html) | Audio | 3.6 |Latest unmerged updates available against v3.4 and v3.10
| WM8280 | Audio | - | Latest unmerged updates available against v3.4 and v3.10. See florida.c & h
| [WM8281](https://www.cirrus.com/en/products/wm8281.html) | Audio | - | Latest unmerged updates available against v3.4 and v3.10. See florida.c & h
| WM8285 | Audio | - | Latest unmerged updates available against v3.4 and v3.10. See clearwater.c & h
| [WM8998](http://www.cirrus.com/en/products/wm8998.html) | Audio | - | Latest unmerged updates available against v3.4 and v3.10. See vegas.c & h
| [WM8510](http://www.cirrus.com/en/products/wm8510.html) | Audio | 2.6.27
| [WM8523](http://www.cirrus.com/en/products/wm8523.html) | Audio | 2.6.33
| [WM8580](http://www.cirrus.com/en/products/wm8580.html) | Audio | 2.6.28
| WM8711 | Audio | 2.6.33
| [WM8727](http://www.cirrus.com/en/products/eol/detail/EOL364.html) | Audio | 2.6.33



