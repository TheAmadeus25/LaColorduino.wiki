# Upload to Colorduino

Before you are starting, make sure you own following things:
* CP2102
* Some Colorduino

❗ **Note: Programming while using a CP210X isn't stable. Sometimes it failed flashing the Colorduino, which results of a corrupted bootloader! In this case it's impossible to repair it without using an AVRISP, USBtinyISP, or similar! Just in case buy one of them. You can find the full list inside of Arduino IDE**

**Arduino IDE** → **Tool** → **Programmer**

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
Now, click **Tool** → **Processor** and select **ATmega328**.

![](https://github.com/TheAmadeus25/LaColorduino/blob/master/WikiFiles/17.PNG?raw=true)

***
Press upload and wait until it finished.