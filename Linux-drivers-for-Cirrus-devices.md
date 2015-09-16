Cirrus provides Linux drivers for a wide range of its products in Linux and works to include these drivers in the standard Linux kernel in order to reduce integration and maintenance costs for users. These drivers use the standard Linux subsystems for the functionality provided by the Cirrus devices, where no standard framework exists Cirrus has contributed frameworks to the kernel. Since standard APIs are used these drivers will work with any processor with Linux support.

The latest versions of our drivers are available from this web site, please see below for details.

##Audio CODECs and AMPs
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
| [WM8728](http://www.cirrus.com/en/products/eol/detail/EOL365.html) | Audio | 2.6.33
| [WM8731](http://www.cirrus.com/en/products/wm8731.html) | Audio | 2.6.21
| [WM8737](https://www.cirrus.com/en/products/wm8737.html) | Audio | 2.6.38
| [WM8741](http://www.cirrus.com/en/products/wm8741.html) | Audio | 2.6.36
| [WM8750](http://www.cirrus.com/en/products/wm8750.html) | Audio | 2.6.21
| [WM8753](http://www.cirrus.com/en/products/wm8753.html) | Audio | 2.6.22
| [WM8770](http://www.cirrus.com/en/products/wm8770.html) | Audio | 2.6.38
| [WM8775](http://www.cirrus.com/en/products/wm8775.html) | Audio | 3.4 | Software compatible with WM8776, explicit support was added in version 3.4 but any version of the WM8776 driver can control this part
| [WM8776](http://www.cirrus.com/en/products/wm8776.html) | Audio | 2.6.32
| [WM8804](https://www.cirrus.com/en/products/wm8804.html) | Audio | 2.6.37
| WM8900 | Audio | 2.6.28
| [WM8903](http://www.cirrus.com/en/products/wm8903.html) | Audio | 2.6.28
| [WM8904](http://www.cirrus.com/en/products/wm8904.html) | Audio | 2.6.34
| [WM8912](http://www.cirrus.com/en/products/wm8912.html) | Audio | 2.6.34 | Register compatible with WM8904, driver is in wm8904.c with 8912-specific updates
| [WM8940](http://www.cirrus.com/en/products/wm8940.html) | Audio | 2.6.31
| [WM8955](http://www.cirrus.com/en/products/eol/detail/EOL406.html) | Audio | 2.6.34
| [WM8958](http://www.cirrus.com/en/products/wm8958.html) | Audio | 2.6.38
| [WM8960](http://www.cirrus.com/en/products/wm8960.html) | Audio | 2.6.31
| WM8961 | Audio | 2.6.32
| [WM8962](http://www.cirrus.com/en/products/wm8962-62b.html) | Audio | 2.6.37
| WM8971 | Audio | 2.6.28
| [WM8974](http://www.cirrus.com/en/products/wm8974.html) | Audio | 2.6.32
| [WM8978](http://www.cirrus.com/en/products/wm8978.html) | Audio | 2.6.34





