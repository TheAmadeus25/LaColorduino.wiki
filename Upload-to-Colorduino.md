Before you are starting, make sure you own following things:
* CP2102
* Some Colorduino
* _(AVRISP etc.)_

❗ **Note: Programming while using a CP210X isn't stable. Sometimes it failed flashing the Colorduino, which results of a corrupted bootloader! In this case it's impossible to repair it without using an AVRISP, USBtinyISP, or similar! Just in case buy one of them. You can find the full list inside of Arduino IDE**

**Arduino IDE** → **Tool** → **Programmer**

***

❗ **Note: There is something you need to know, to avoid any damage! Most of the Colorduino Shield has a little switch. It's important to switch it to _Terminal_. In this case it gets his power from these green jack instead of USB. That is important, because we use 6.5V-7.5V.**

![](https://github.com/TheAmadeus25/LaColorduino/blob/master/Photos/Colorduino/IMG_1828-2.png?raw=true)

***

Connect the CP210X to the Colorduino:

| CP210X  | Colorduino |
| :-----: | :--------: |
| DTR     | DTR        |
| RXI     | TXD        |
| TXO     | RXD        |
| VCC     | VDD        |
| GND     | GND        |
| CTS     | -/-        |

For flashing the Colorduino, please use the older version of Arduino IDE (1.6.0).

Just click **Tool** → **Board** and choose **Arduino Nano**.

![](https://github.com/TheAmadeus25/LaColorduino/blob/master/WikiFiles/16.PNG?raw=true)

***
Now, click **Tool** → **Processor** and select **ATmega328/P**.

![](https://github.com/TheAmadeus25/LaColorduino/blob/master/WikiFiles/17.PNG?raw=true)

***

At this point, I highly recommended **[Calibrate your Colorduino](https://github.com/TheAmadeus25/LaColorduino/wiki/Calibration-of-Colorduino)**! 

***
In case of **A_LaColorduino_Icon** or **B_Calibration**, just press upload and wait until it finished. You don't need to change anything inside the Source code.

If you want to upload **A_LaColorduino**, you need change **[this line](https://github.com/TheAmadeus25/LaColorduino/blob/d8b1e57e33b64cf90534c031d10796a04fb258ba/Sourcecode%20(Alpha)/A_LaColorduino/A_LaColorduino.ino#L34)** before:

`#define Unit_Pos x`

❗ **Note: Not all numbers are possible, because I had to split up!**

| Number | A_Colorduino_Icon | A_Colorduino |
| :----: | :---------------: | :----------: |
| 0      | ✔ (default)      | ❌           |
| 1      | ❌               | ✔            |
| 2      | ❌               | ✔            |
| 3      | ❌               | ✔            |
| 4      | ❌               | ✔            |

Here are two useful order for this System:

| 0                 | 1            | 2            | 3            | 4            |
| :---------------: | :----------: | :----------: | :----------: | :----------: |
| A_Colorduino_Icon | A_Colorduino | A_Colorduino | A_Colorduino | A_Colorduino |

| 1            | 2            | 3            | 4            | 0                 |
| :----------: | :----------: | :----------: | :----------: | :---------------: |
| A_Colorduino | A_Colorduino | A_Colorduino | A_Colorduino | A_Colorduino_Icon |

Now, hit the upload button. Finish.