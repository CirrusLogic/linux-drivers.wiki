Cirrus provides Linux drivers for a wide range of its products in Linux and works to include these drivers in the standard Linux kernel in order to reduce integration and maintenance costs for users. These drivers use the standard Linux subsystems for the functionality provided by the Cirrus devices, where no standard framework exists Cirrus has contributed frameworks to the kernel. Since standard APIs are used these drivers will work with any processor with Linux support.

##Supported devices
This table lists products for which Linux drivers are currently available. Where drivers have been merged into to the standard kernel the earliest version where the driver appears is also listed. Where latest updates are available from this GitHub repository that have not yet been merged into the mainline Linux kernel this is noted.

|  Product  | Type | in mainline kernel from | Notes
| :---------| :-------- | :-------------- | :-----------------------------
| [CS35L32](http://www.cirrus.com/en/products/cs35l32.html) | Amp | 3.18
| [CS4265](http://www.cirrus.com/en/products/cs4265.html) | Codec | 3.17
| [CS4270](http://www.cirrus.com/en/products/cs4270.html) | Codec | 2.6.24
| [CS4271](http://www.cirrus.com/en/products/cs4271.html) | Codec | 2.6.39
| [CS42L51](http://www.cirrus.com/en/products/cs42l51.html) | Codec | 2.6.36
| [CS42L52](http://www.cirrus.com/en/products/cs42l52.html) | Codec | 3.5
| [CS42L56](http://www.cirrus.com/en/products/cs42l56.html) | Codec | 3.16
| [CS42L73](http://www.cirrus.com/en/products/cs42l73.html) | Codec | 3.3
| [CS42448](http://www.cirrus.com/en/products/cs42448.html) | Codec | 3.15 | Supported by cs42xx8.c & .h
| [CS42888](http://www.cirrus.com/en/products/cs42888.html) | Codec | 3.15 | Supported by cs42xx8.c & .h
| [CS4349](http://www.cirrus.com/en/products/cs4349.html) | DAC | 4.3
| CS47L24 | Smart Codec | - | See [[Cirrus Logic Arizona drivers]]
