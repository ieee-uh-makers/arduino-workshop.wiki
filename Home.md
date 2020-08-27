# Welcome to the arduino-workshop wiki!

Arduino is an open-source hardware and software company, project and user community that designs and manufactures single-board micro controllers and micro controller kits for building digital devices. People can choose to buy the board on their [website](https://www.arduino.cc/en/main/boards) or buy an arduino compatible board offered by several manufacturers on the market. Arduino [does not mind](https://arstechnica.com/information-technology/2013/10/arduino-creator-explains-why-open-source-matters-in-hardware-too/) sharing or open sourcing their hardware design files to manufacturers so they can make their own arduino compatible boards. Arduino believes this will lead to more arduino-compatible hardware on the market and importantly more projects using the hardware to solve problems.

A micro controller is chip that contains three things:
* one or more [processing cores](https://en.wikipedia.org/wiki/Central_processing_unit),
* [random access memory](https://en.wikipedia.org/wiki/Random-access_memory) (RAM), and
* input and output [pins](https://en.wikipedia.org/wiki/General-purpose_input/output) that are programmable by the user.

The input and output pins quite packed and are not friendly for beginner users to access with their fingers. When the chip is put on a board with features such as [headers](https://en.wikipedia.org/wiki/Pin_header) to make the pins easier to access and [memory](https://en.wikipedia.org/wiki/Non-volatile_random-access_memory) to store your code when power is off, the combination is called a kit. We will be using the kit offered by library for this workshop.

## Setting Up Your Development Environment

_Setting up Your Development Environment_ involves several steps. The steps below are performed on a Windows 10 computer.

### Step 1

Download the Arduino IDE from the arduino website [here](https://www.arduino.cc/en/main/software). Choose the _Windows Installer, for Windows 7 and Up_ option shown below:

![Windows Installer Option](https://github.com/ieee-uh-makers/arduino-workshop/blob/master/images/home-arduino-windows-installer-link.PNG)

If prompted to donate, hit _Just Download_. You should get a .exe file.

An IDE is short for an integrated development environment. The environment comes with
* a special text editor to write C++ code
* a compiler to translate your code into machine code that your micro controller can understand, and
* a tool to upload the machine code to your kit's memory

### Step 2

Run the .exe file and install the Arduino IDE.

When prompted for the Installation Options as shown below:

![Installation Options](https://github.com/ieee-uh-makers/arduino-workshop/blob/master/images/home-arduino-installation-options.PNG)

hit _Next_.

When prompted for the Installation Folder as shown below:

![Installation Folder](https://github.com/ieee-uh-makers/arduino-workshop/blob/master/images/home-arduino-installation-folder.PNG)

hit _Install_.

When prompted to install device software from Adafruit as shown below:

![Device Software From Adafruit](https://github.com/ieee-uh-makers/arduino-workshop/blob/master/images/home-arduino-adafruit-ports-device-software.PNG)

hit _Install_.

When prompted to install device software from Arduino, as shown below:

![Device Software From Arduino](https://github.com/ieee-uh-makers/arduino-workshop/blob/master/images/home-arduino-usb-driver-device-software.PNG)

hit _Install_.

When the installer says the setup is complete, as shown below:

![Installation Complete](https://github.com/ieee-uh-makers/arduino-workshop/blob/master/images/home-arduino-setup-complete.PNG)

hit _Close_.

You should see a shortcut to the Arduino IDE in your Windows _Start Menu_. You should also see the installed files in the `C:\Program Files (x86)\Arduino` path.

### Step 3

Run the the Arduino IDE. A shortcut should be in your Windows _Start Menu_.

If prompted that 'Windows Defender Firewall has blocked some features of this app', select the options as shown below:

![Windows Defender Firewall Prompt](https://github.com/ieee-uh-makers/arduino-workshop/blob/master/images/home-windows-firewall.PNG)

and hit _Allow access_.

You should see the Arduino IDE below:

![Arduino IDE](https://github.com/ieee-uh-makers/arduino-workshop/blob/master/images/home-arduino-ide.PNG)

### Step 4

In this workshop, you'll be using the Adafruit's [Circuit Playground Bluefruit](https://www.adafruit.com/product/4333) board which is compatible with our Arduino IDE. The board comes with a [Nordic nRF52](https://www.nordicsemi.com/Products/Low-power-short-range-wireless/nRF52832) microcontroller which features an [ARM Cortex-M4](https://en.wikipedia.org/wiki/ARM_Cortex-M#Cortex-M4) microprocessor. The board also comes with built-in hardware such as sensors and touch inputs. An overview of the board is given [here](https://learn.adafruit.com/adafruit-circuit-playground-express?view=all). You'll first use the built-in hardware to complete our lessons and then with discrete hardware components.

Add the URL for the Adafruit Bluefruit nRF52 Board Support Package to the Arduino IDE. To do this, click _File > Preferences_.

Locate the _Additional Boards Manager URLs_ box and enter ```https://www.adafruit.com/package_adafruit_index.json``` as shown below:

![Arduino IDE](https://github.com/ieee-uh-makers/arduino-workshop/blob/master/images/home-setupdev-step4a.PNG)

Hit _Close_ in Preferences.

Install the Adafruit Bluefruit nRF52 Board Support Package for the Arduino IDE. To do this, click _Tools > Board > Boards Manager ..._ as shown below:

![Arduino IDE](https://github.com/ieee-uh-makers/arduino-workshop/blob/master/images/home-setupdev-step4b.png)

Search and install _Arduino SAMD Boards (32-bits ARM Cortex-M0+)_ as shown below:

![Arduino IDE](https://github.com/ieee-uh-makers/arduino-workshop/blob/master/images/home-setupdev-step4c.png)

Hit _Close_ in Boards Manager.

Enable the board by clicking _Tools > Board > Adafruit nRF52 Boards > Adafruit Circuit Playground Bluefruit_. You should see the Arduino IDE indicate the selected board you selected as shown below:

![Arduino IDE](https://github.com/ieee-uh-makers/arduino-workshop/blob/master/images/home-setupdev-step4d.png)

### Step 5

Test your Arduino IDE can access Circuit Playground Bluefruit board. To do this, connect your computer to the Circuit Playground Bluefruit board using a USB cable. Then click _Upload_ as shown below:

![Arduino IDE](https://github.com/ieee-uh-makers/arduino-workshop/blob/master/images/home-setupdev-step5a.png)

This should _compile_ and _upload_ the code or _sketch_ to the Circuit Playground Bluefruit board.

You should see this output:

![Arduino IDE](https://github.com/ieee-uh-makers/arduino-workshop/blob/master/images/home-setupdev-step5b.png)

If you do, you're ready to go to Tutorial 1!

If not, see _Troubleshooting_ below:

### Troubleshooting

#### Error: Couldn't find a Board on the selected port

The upload might fail with this error: _Couldn't find a Board on the selected port_. You need to locate what port your Circuit Playground Express board is on. To do this click Start and type _Device Manager_. Click _Device Manager_ under _Best Match_.

In _Device Manager_, locate _Ports (COM & LPT)_. Unplug and plug your Circuit Playground Express board. The COM port that appears in the list of ports is the one you need to set your Arduino IDE to upload to.

Let's pretend you determined the board was on COM port 6 as shown below:

![Arduino IDE](https://github.com/ieee-uh-makers/arduino-workshop/blob/master/images/home-arduino-test3-board.PNG)

To set your Arduino IDE to upload to this port, click Tools > Port > COM6. Then try the uploading again.

