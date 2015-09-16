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
| [CS35L32](http://www.cirrus.com/en/products/cs35l32.html) | Audio | | |
| [CS4265}(http://www.cirrus.com/en/products/cs4265.html) | Ａｕｄｉｏ | | |
| [CS4270](http://www.cirrus.com/en/products/cs4270.html) | Audio　｜　｜　｜
｜［ＣＳ４２７１］（http://www.cirrus.com/en/products/cs4271.html）　｜　Ａｕｄｉｏ　｜|｜
｜　［ＣＳ４２Ｌ５１］（http://www.cirrus.com/en/products/cs42l51.html）　｜　Ａｕｄｉｏ　｜　｜
｜　［ＣＳ４２Ｌ５２｝（http://www.cirrus.com/en/products/cs42l52.html）｜Audio ｜　｜　｜
｜　［ＣＳ４２Ｌ５６｝（http://www.cirrus.com/en/products/cs42l56.html?prodKey=CS42L56）| | |
| [CS42L73](http://www.cirrus.com/en/products/cs42l73.html) | Audio｜　｜　｜
| [WM1811](https://www.cirrus.com/en/products/wm1811.html) | Audio | 3.2 | Register compatible with WM8994, supported by same driver
|[WM2000](http://www.cirrus.com/en/products/eol/detail/EOL386.html) | Audio | 2.6.34 |
| [WM2200](http://www.cirrus.com/en/products/eol/detail/EOL387.html) | Audio | 3.4 |
| WM5100 | Audio | 3.2 |
| [WM5102](http://www.cirrus.com/en/products/wm5102.html) | Audio | 3.6 |Latest unmerged updates available against v3.4 and v3.10 |
| WM8280 | Audio | - | Latest unmerged updates available against v3.4 and v3.10 |
| [WM8281](https://www.cirrus.com/en/products/wm8281.html) | Audio | - | Latest unmerged updates available against v3.4 and v3.10 |

