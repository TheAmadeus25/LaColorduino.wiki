# Arduino IDE
**NOTE! For programming you will need TWO different version of Arduino IDE!**
***
Visit the **[Homepage](https://www.arduino.cc/en/Main/Software)** and go to **Software → 
[Downloads](https://www.arduino.cc/en/Main/Software)**. Don't use the Windows-Store Version. It doesn't include Python for OTA (Over-the-Air update) and it's not compatible with some feature we will use later.

![](https://github.com/TheAmadeus25/LaColorduino/blob/master/WikiFiles/1-git.png)
***
If there is a newer version released, just scroll down until **Previous Releases → [previous version of the current release](https://www.arduino.cc/en/Main/OldSoftwareReleases#previous)**

![](https://github.com/TheAmadeus25/LaColorduino/blob/master/WikiFiles/7.PNG)
***
Now, you need to download two files/software:

| Version       | Type          | Purpose       |
| :-----------: | :-----------: | ------------- |
| 1.8.7         | installer     | ESP8266       |
| 1.6.0         | zip-file      | Colorduino    |

![](https://github.com/TheAmadeus25/LaColorduino/blob/master/WikiFiles/8-git.PNG)
***
After Downloading, just install **1.8.7** and accept everything.
Don't forget to unzip **1.6.0** in a location you want but not in the same direction of **1.8.7**!

![](https://github.com/TheAmadeus25/LaColorduino/blob/master/WikiFiles/2.PNG)

![](https://github.com/TheAmadeus25/LaColorduino/blob/master/WikiFiles/3.PNG)

![](https://github.com/TheAmadeus25/LaColorduino/blob/master/WikiFiles/4.PNG)

![](https://github.com/TheAmadeus25/LaColorduino/blob/master/WikiFiles/5.PNG)

![](https://github.com/TheAmadeus25/LaColorduino/blob/master/WikiFiles/6.PNG)

***
If the installation is completed, you can start to test if everything works well.

![](https://github.com/TheAmadeus25/LaColorduino/blob/master/WikiFiles/11x.PNG)
***
# Settings
It's necessary for our project.
Just open **Data → Setting** (or similar)

![](https://github.com/TheAmadeus25/LaColorduino/blob/master/WikiFiles/12.1-git.PNG)

At _Additional Board_ we are add following source for ESP8266-XX:

**`http://arduino.esp8266.com/stable/package_esp8266com_index.json`**

Personal, I prefer those Settings, too.

![](https://github.com/TheAmadeus25/LaColorduino/blob/master/WikiFiles/12.2-git.PNG)
***
# Libraries
We need a bunch of libraries to get our Smartwatch to work. The easiest and most reliable way to do this is, by using the download-manager inside the IDE.
Just click Tool -> Board:xxx -> Board Manager

![](LaColorduino/WikiFiles/13.1-git.PNG)