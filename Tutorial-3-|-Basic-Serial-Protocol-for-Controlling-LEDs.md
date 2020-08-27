# Basic Serial Protocol for Controlling LEDs

In a future tutorial, you will develop for a more powerful [ESP32 microcontroller](https://en.wikipedia.org/wiki/ESP32) designed by [EspressIf](https://www.espressif.com/). Many companies sell boards based on this microcontroller. An example of a board on the market is [here](https://www.amazon.com/HiLetgo-ESP-WROOM-32-Development-Microcontroller-Integrated/dp/B0718T232Z/). The ESP32 microcontroller runs at 160 MHz and has 520 KiB of RAM. In comparison, the Circuit Playground Express [microcontroller](https://www.microchip.com/wwwproducts/en/ATsamd21g18) runs at 48 MHz and has 32 KiB of RAM.

The Adafruit [Circuit Playground Library](https://github.com/adafruit/Adafruit_CircuitPlayground) you've been using only works on Circuit Playground Express boards. Rewrite the _Making a Blinky_ project in _Tutorial One_ so that you can control the LEDs without using the Circuit Playground Library. You will control the LEDs using two methods. The first method is by _Implementing a Basic serial Protocol_ and the second method is by _Using the _FastLED_ Library_ which implements the protocol for you. You need to find the pin number of the conductor connecting the LED strip to the microcontroller to use either method.

## Finding the Pin Number

According to this [pinout diagram](https://learn.adafruit.com/assets/47156), your Arduino IDE refers to the conductor connecting the LED strip to the microcontroller as  _pin 8_. You can send a high or low signal through the conductor using [digitalWrite()](https://www.arduino.cc/reference/en/language/functions/digital-io/digitalwrite/) where the number 8 is the first function parameter. Notice in the pinout diagram that the conductor for _pin 8_ does not expose a metal pad for you to connect to.

You want to be prepared to work with a more powerful microcontroller that does not have LEDs and sensors built into the board. In this tutorial, pretend:

* the LED strip is a separate part not integrated in the microcontroller board
* the conductor for _pin 8_ exposes a metal pad, and
* you connected the LED strip to _pin 8_

## Method 1: Implementing a Basic Serial Protocol

You need to find the model number of the LED strip control circuit and use the model number to lookup documentation on what protocol is used to control the the LEDs.

### Finding the Model Number of the LED Strip Control Circuit 

According the Adafruit [product page](https://www.adafruit.com/product/1426) of a comparable LED strip, the LED strip uses the WS2812B control circuit. Documentation on this circuit can be found [here](https://cdn-shop.adafruit.com/datasheets/WS2812B.pdf). The documentation is not well written and does not easily explain the operation of the circuit to beginner programmers. You need to check online if this information has been explained by other.

A well written explanation of the circuit's operation can be found in [this article](https://www.embeddedrelated.com/showarticle/528.php).

#### Data Signal

The WS2812B control circuit, built into each LED, uses combinations of red (R), and green (G), and blue (B) light to produce almost any color. Data control circuit has a _data line_ which processes data in chunks.

A chunk is the 24-bit RGB brightness level sent from your program to the LED strip. The brightness level is encoded in the chunk as 0xBBRRGG where:

* BB is an 8 bit brightness level for blue
* RR is an 8 bit brightness level for red
* GG is an 8 bit brightness level for green

Look at the c++ array below:

```c++
unsigned int data[] = {
  0x00FFFFFF, // white
  0x00FF0000, // blue
  0x0000FF00, // red
  0x000000FF, // green
  0x00000000, // off
  0x00000000, // off
  0x00000000, // off
  0x00000000  // off
};
```

Imagine you wrote a program to:

* loop through the eight elements in the array
* identify the 24 right-most bits in the element as a _chunk_
* process each bit in the _chunk_, from right to left, and determine if the bit represents a _0 bit_ signal and a _1 bit_ signal
* send each signal to the _data line_ of the WS2812B control circuit, and
* insert a 1 second _delay_ before processing the next element

If you uploaded this program to your Arduino, then _Pixel 0_ would change from white, blue, red, green over a period of four seconds. Then _Pixel 0_ would turn off for four seconds before changing to white again.

If you adjusted the program to only put in a 1 second _delay_ after processing the fourth and last element, then:

* _Pixel 0_ will turn white and blink on and off
* _Pixel 1_ will turn blue and blink on and off
* _Pixel 2_ will light red and blink on and off, and
* _Pixel 3_ will light green and blink on and off.

The pixels will blink in unison.

You can control as many LEDs as you'd like - tens, hundreds, or thousands - all at the same time by inserting the _delays_ in appropriate parts of the data stream which you control. During a _delay_, the _data line_ should be held at 0 volts or _LO_.

The time the _data line_ is held _LO_ is not completely arbitrary and determines whether 1 or more pixels get updated. The limitations on the time the _data line_ is held _LO_ and how the WS2812B control circuit expects your program to encode the _0 bit_ and _1 bit_ signals are covered in the next section about the _Clock Signal_ that is integrated into your data.

#### Clock Signal

According to the article, the circuit protocol involves [self-clocking](https://en.wikipedia.org/wiki/Self-clocking_signal) serial data.

The article explains three kinds of clock signals including the self-clocking signal used by the LED strip:

> All serial data protocols require a clock to reassemble the received data.  This clock may be an explicit clock signal such as the SCK line on an SPI device, or the clock may be an implicit, pre-agreed clock such as the baud rate settings on a UART device (with the START and STOP bits serving to synchronize the data to the pre-agreed clock), or the clock may be built into the serial data stream.  The WS2812B uses a form of this 3rd method, whereby every bit consists of a '1' followed by a '0', and the bit value is determined solely by whether the '1' interval is longer or shorter than the '0' interval.

According to the article, the WS2812B defines the bits as:

* 0 bit: 0.40us HI, 0.85us LO
* 1 bit: 0.80us HI, 0.45us LO

where each bit has +/- 0.15us of error.

If the _data line_ is held _LO_ for greater than 50 ms, the WS2812B control circuit resets. The next time the circuit processes a data chunk, the next pixel to be updated will be _Pixel 0_.

Notice the timing of your code requires nanosecond precision in order to accurately produce the 0 and 1 bit signals. The _freertos_ library is [typically](https://freertos.org/FreeRTOS_Support_Forum_Archive/August_2011/freertos_Increase_the_tick_resolution_4672996.html) configured to provide you 1 millisecond precision and changing the configuration to provide higher precision is [not recommended](https://www.freertos.org/FreeRTOS_Support_Forum_Archive/May_2012/freertos_Tick_Rate_vs_Performance_of_RTOS_5283865.html) as _freetos_ will have trouble multitasking.

You can achieve nanosecond resolution by taking advantage that your microprocessor's clock runs at 48 MHz and that [instructions](https://en.wikipedia.org/wiki/Machine_code#Instruction_set) for your [ARM-based](https://en.wikipedia.org/wiki/ARM_architecture) processor can take a one or more clock cycles. The number of clock cycles used per instruction by your processor is documented in the ARM Developer article [here]. Notice the article lists the [NOP](https://en.wikipedia.org/wiki/NOP_(code)) or Not an Operation instruction as taking one clock cycle to complete.

Improvise a delay on order of nanoseconds by having your program execute one or more NOPs. To do this you need to represent the 0 and 1 bits above in terms of clock cycles instead of time.

### Doing Math

Recall your microprocessor's clock signal has a frequency of 48 MHz. The period of the signal is ```1/48``` MHz or ```1/(48*10^6)``` Hz.

#### 0 bit

Represent the 0 bit in terms of clock cycles by solving the equations below for HI and LO

```matlab
0.40*10^-6 = HI * 1/(48*10^6)

0.85*10^-6 = LO * 1/(48*10^6)
```

where HI is number of clock cycles needed in order to achieve a period of ```0.40*10^-6``` microseconds and LO is the number of clock cycles needed to achieve a period of ```0.85*10^-6``` microseconds.

You should find:

* HI to be 19.2 clock cycles or just 19 NOPs, and
* LO to be 40.8 clock cycles or just 40 NOPs.

#### 1 bit

Represent the 0 bit in terms of clock cycles by solving the equations below for HI and LO

```matlab
0.80*10^-6 = HI * 1/(48*10^6)

0.45*10^-6 = LO * 1/(48*10^6)
```

where HI is number of clock cycles needed in order to achieve a period of ```0.80*10^-6``` microseconds and LO is the number of clock cycles needed to achieve a period of ```0.45*10^-6``` microseconds.

You should find:

* HI to be 38.4 clock cycles or just 38 NOPs, and
* LO to be 21.6 clock cycles or just 21 NOPs.

Now you need to find out how to write a NOP instruction in c++.

### Writing a NOP

To write a line that implements a NOP, you must use special c++ keywords and ARM [assembly](https://en.wikipedia.org/wiki/Assembly_language) code like this:

```c++
__asm__ __volatile__ ("nop\n\t")
```

An explanation for ```__asm__ __volatile__``` can be found [here](https://stackoverflow.com/questions/26456510/what-does-asm-volatile-do-in-c).

An example of using NOPs to create a delay of 10 cycles is shown below:

```c++
#define NOP __asm__ __volatile__ ("nop\n\t")

void setup() {
  Serial.begin(115200);
  Serial.println("program started");

  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;

  Serial.println("program finished"); // it took 20 cpu cycles since the 'program started' to reach this line
}

void loop() {

}
```

Notice the example uses the ```#define NOP``` [preprocessor directive](http://www.cplusplus.com/doc/tutorial/preprocessor/) to write compact code.

### Implementing the 1 and 0 bit signals

Make _pixel 0_ turn white for one second and then off for one second in a loop. Do this by using the template code below to implement _sendLedOnBit()_, sendLedOffBit() and writeLedDataChunk(). The _sendLedOnBit()_ function corresponds with the 1 bit signal and the _sendLedOffBit()_ function corresponds with the 0 bit signal. Implement the 1 and 0 bit signals using the NOP instruction and [digitalWrite()](https://www.arduino.cc/reference/en/language/functions/digital-io/digitalwrite/). Notice the useful definitions for LED_PIN and NOP in the template. Recall the LED strip is connected to the microcontroller on _pin 8_ so you pass the number 8 or LED_PIN as the first parameter to _digitalWrite()_.

```c++
#define LED_PIN 8
#define NOP __asm__ __volatile__ ("nop\n\t")

inline void sendLedOnBit() {
  // this sends the 1 bit signal.
  // use your digitalWrite() functions and your NOPs here
}

inline void sendLedOffBit() {
  // this sends the 0 bit signal.
  // use your digitalWrite() functions and your NOPs here
}

inline void writeLedDataChunk(unsigned int chunk) {
  // chunk is the 24-bit RGB brightness level data to be sent to the LED strip.
  // the data is encoded in the chunk as 0x00BBRRGG where:
  // - BB is an 8 bit brightness level for blue
  // - RR is an 8 bit brightness level for red
  // - GG is an 8 bit brightness level for green
  //
  // for each bit in chunk, going from right-to-left, call the
  // corresponding sendLedOnBit() and sendLedOffBit() function.
  // do not transfer the 4 left-most bits
}

void setup() {
  pinMode(LED_PIN, OUTPUT);
  digitalWrite(LED_PIN, 0);
}

unsigned int data[] = {
  0x00FFFFFF, // white
  0x00FF0000, // blue
  0x0000FF00, // red
  0x000000FF, // green
  0x00000000, // off
  0x00000000, // off
  0x00000000, // off
  0x00000000  // off
};

void loop() {
  writeLedDataChunk(data[0]); // sends pixel 0 the color white encoded as 0x00FFFFFF
  delay(1000);
  writeLedDataChunk(0); // sends pixel 0 zero brightness
}
```

Your code should be comparable to the example below:

<details>
  <summary>t3-basic-serial-protocol.ino</summary>
  <p>

```c++
#define LED_PIN 8
#define NOP __asm__ __volatile__ ("nop\n\t")

inline void sendLedOnBit() {
  // this sends the 1 bit signal.

  digitalWrite(LED_PIN, 1);

  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;

  digitalWrite(LED_PIN, 0);

  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP;
}

inline void sendLedOffBit() {
  // this sends the 0 bit signal.

  digitalWrite(LED_PIN, 1);

  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;

  digitalWrite(LED_PIN, 0);

  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
}

inline void writeLedDataChunk(unsigned int chunk) {
  // chunk is the 24-bit RGB brightness level data to be sent to the LED strip.
  // the data is encoded in the chunk as 0x00BBRRGG where:
  // - BB is an 8 bit brightness level for blue
  // - RR is an 8 bit brightness level for red
  // - GG is an 8 bit brightness level for green
  //
  // for each bit in chunk, going from right-to-left, call the
  // corresponding sendLedOnBit() and sendLedOffBit() function.
  // do not transfer the 4 left-most bits

  for (unsigned int i = 0; i < 24; i++) {
    if (chunk & 0x00000001) {
      sendLedOnBit();
    } else {
      sendLedOffBit();
    }
    
    chunk = chunk >> 1;
  }
}

void setup() {
  pinMode(LED_PIN, OUTPUT);
  digitalWrite(LED_PIN, 0);
}

unsigned int data[] = {
  0x00FFFFFF, // white
  0x00FF0000, // blue
  0x0000FF00, // red
  0x000000FF, // green
  0x00000000, // off
  0x00000000, // off
  0x00000000, // off
  0x00000000  // off
};

void loop() {
  writeLedDataChunk(data[0]); // sends pixel 0 the color white encoded as 0x00FFFFFF
  delay(1000);
  writeLedDataChunk(data[4]); // sends pixel 0 zero brightness
                              // alternatively, we could have just wrote
                              // writeLedDataChunk(0)
}
```
  </p>
</details>

Upload your code to your Arduino. Do you see the _pixel 0_ blinking the color white?

### Nanosecond Speed Optimization

If your code resembles the example above, your Arduino will have _pixel 0_ stuck on the color white and never blink off.

Locate this snippet of code:

```c++
inline void sendLedOffBit() {
  // this sends the 0 bit signal.

  digitalWrite(LED_PIN, 1);

  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;

  digitalWrite(LED_PIN, 0);

  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
}
```

Recall the _0 bit_ and _1 bit_ signals are composed of HI and LO signals. The duration of the HI and LO signals require clock cycle precision. A reason why _pixel 0_ is not blinking is because your calls to _digitalWrite()_ are [too slow](https://forum.arduino.cc/index.php?topic=334073.0). An explanation of the slowness is given by [Arduino](https://www.arduino.cc/en/Reference/PortManipulation):

> You may need to be able to turn pins on and off very quickly, meaning within fractions of a microsecond. If you look at the source code ... you will see that digitalRead() and digitalWrite() are each about a dozen or so lines of code, which get compiled into quite a few machine instructions.

Each machine instruction requires one clock cycle at 48 MHz, which can add up in time-sensitive applications. The calls to _digitalWrite()_ are distorting the HI and LO signals in the example code above.

The solution is to directly write data to special regions in the microcontroller's [RAM](https://en.wikipedia.org/wiki/Random-access_memory). These regions will tell the microcontroller what HI or LO signal to output for each pin. Microcontroller designers typically like to refer to each pin by bit number when designing their [machine code](https://en.wikipedia.org/wiki/Machine_code). Because [processor registers](https://en.wikipedia.org/wiki/Processor_register) have a finite size in bits, pins on microcontrollers are typically organized in groups called _Ports_. Modifying the input/output direction or voltage level for a pin in a Port group involves identifying the pin, near or at a Port [memory address](https://en.wikipedia.org/wiki/Memory_address), by bit number. The bit you determine is the bit you modify. When you modify a Port this way, this is called Direct Port Manipulation.

Arduino-compliant microcontrollers typically exposes a ```PORT``` [data structure](http://www.cplusplus.com/doc/tutorial/structures/) that's always accessible any part of your Sketch. The data structure definition for PORT can be found in ```C:\Users\user\Documents\ArduinoData\packages\arduino\hardware\samd\1.8.3\bootloaders\mzero\Bootloader_D21\src\ASF\sam0\utils\cmsis\samd21\include\component\port.h```. The structure is setup so you don't need read the processor's [data sheet](http://ww1.microchip.com/downloads/en/DeviceDoc/SAM_D21_DA1_Family_DataSheet_DS40001882F.pdf) to find memory address of the Port you want to modify. But you do need to find out what _Port_ your pin belongs in. According to this [diagram](https://cdn-learn.adafruit.com/assets/assets/000/047/156/original/circuit_playground_Adafruit_Circuit_Playground_Express_Pinout.png?1507829017), your ```LED_PIN```, or _Pin 8_ in your code, is also known by the port ID _PB23_. The port ID means Port B and Pin 23. Be careful! The port ID redefines the pin number again which can cause confusion whenever you discuss your code with other people.

Using the code example above, update _sendLedOnBit()_ and _sendLedOffBit()_ with these changes:

* replace ```digitalWrite(LED_PIN, 1);``` with ```PORT->Group[PORTB].OUTSET.reg = PORT_PB23;``` and
* replace ```digitalWrite(LED_PIN, 0)``` with ```PORT->Group[PORTB].OUTCLR.reg = PORT_PB23;```.

Your microcontroller has two _Port Group_ definitions, ```PORTA``` and ```PORTB```. _Port Group and Pin Number_ definitions like ```PORT_PB23``` can be found the in ```C:\Users\user\Documents\ArduinoData\packages\arduino\hardware\samd\1.8.3\bootloaders\mzero\Bootloader_D21\src\ASF\sam0\utils\cmsis\samd21\include\pio\samd21g18a.h```

Your changes should look similar to the code example below:

<details>
  <summary>updates to sendLedOnBit() and sendLedOffBit()</summary>
  <p>

```c++
inline void sendLedOnBit() {
  // this sends the 1 bit signal.

  PORT->Group[PORTB].OUTSET.reg = PORT_PB23; // like digitalWrite(LED_PIN, 1) but faster

  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;

  PORT->Group[PORTB].OUTCLR.reg // like digitalWrite(LED_PIN, 0) but faster

  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP;
}

inline void sendLedOffBit() {
  // this sends the 0 bit signal.

  PORT->Group[PORTB].OUTSET.reg = PORT_PB23; // like digitalWrite(LED_PIN, 1) but faster

  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;

  PORT->Group[PORTB].OUTCLR.reg // like digitalWrite(LED_PIN, 0) but faster

  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
}
```
  </p>
</details>

Upload your code to your Arduino. Do you see the _pixel 0_ blinking the color white now?

### Fine Tuning Your Signal Timing

If your changes look similar to the code example above, you still see _pixel 0_ stuck on the color white, and never blink on and off.

Update _sendLedOnBit()_ and _sendLedOffBit()_ to look like this:

```c++
inline void sendLedOnBit() {
  // this sends the 1 bit signal.

  PORT->Group[PORTB].OUTSET.reg = PORT_PB23; // like digitalWrite(LED_PIN, 1) but faster

  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; //NOP; NOP; NOP;

  PORT->Group[PORTB].OUTCLR.reg // like digitalWrite(LED_PIN, 0) but faster

  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP;
}

inline void sendLedOffBit() {
  // this sends the 0 bit signal.

  PORT->Group[PORTB].OUTSET.reg = PORT_PB23; // like digitalWrite(LED_PIN, 1) but faster

  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; //NOP; NOP; NOP;

  PORT->Group[PORTB].OUTCLR.reg // like digitalWrite(LED_PIN, 0) but faster

  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
}
```

Upload the changes to your Arduino. You should see _pixel 0_ lit white and blinking.

Notice in the change above we commented out some NOP's in order to create _0 bit_ and _1 bit_ signals the LED strip can understand. The number of NOPs to comment out was found by trial and error.

### Lighting More Than One Pixel

You probably want to control more than one pixel and set them to a variety of colors. The code example below, which is based on your previous work, shows how you can do this:

<details>
  <summary>t3-basic-serial-protocol.ino</summary>
  <p>

```c++
#define LED_PIN 8
#define NOP __asm__ __volatile__ ("nop\n\t")

inline void sendLedOnBit() {
  PORT->Group[PORTB].OUTSET.reg = PORT_PB23; // like digitalWrite(LED_PIN, 1) but faster

  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; //NOP; NOP; NOP;

  PORT->Group[PORTB].OUTCLR.reg = PORT_PB23; // like digitalWrite(LED_PIN, 0) but faster

  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP;
}

inline void sendLedOffBit() {
  PORT->Group[PORTB].OUTSET.reg = PORT_PB23; // like digitalWrite(LED_PIN, 1) but faster

  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; //NOP; NOP; NOP;

  PORT->Group[PORTB].OUTCLR.reg = PORT_PB23; // like digitalWrite(LED_PIN, 0) but faster

  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
  NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP; NOP;
}

inline void writeLedDataChunk(unsigned int chunk) {
  for (unsigned int i = 0; i < 24; i++) {
    if (chunk & 0x00000001) {
      sendLedOnBit();
    } else {
      sendLedOffBit();
    }
    
    chunk = chunk >> 1;
  }
}

void setup() {
  pinMode(LED_PIN, OUTPUT);
  digitalWrite(LED_PIN, 0);
}

unsigned int data[] = {
  0x00FFFFFF, // white
  0x00FF0000, // blue
  0x0000FF00, // red
  0x000000FF, // green
  0x00000000, // off
  0x00000000, // off
  0x00000000, // off
  0x00000000  // off
};

void loop() {
  writeLedDataChunk(data[0]); // sends pixel 0 the color white encoded as 0x00FFFFFF
  writeLedDataChunk(data[1]); // sends pixel 1 the color blue encoded as 0x00FF0000
  writeLedDataChunk(data[2]); // sends pixel 2 the color red encoded as 0x0000FF00
  writeLedDataChunk(data[3]); // sends pixel 3 the color green encoded as 0x000000FF

  delay(1000); // per LED serial protocol, a delay of 50 ms or greater 
               // is required to reset brightness levels again

  writeLedDataChunk(data[4]); // sends pixel 0 zero brightness
  writeLedDataChunk(data[5]); // sends pixel 1 zero brightness
  writeLedDataChunk(data[6]); // sends pixel 2 zero brightness
  writeLedDataChunk(data[7]); // sends pixel 3 zero brightness
  
  delay(1000);
}
```
  </p>
</details>

## Method 2: FastLED Library

The _FastLED_ library works on many microcontroller boards and brands of RGB LED strips, including the [Adafruit NeoPixels](https://www.adafruit.com/category/168) LED strip.

Install the _FastLED_ library. To do this, click _Tools > Manage Libraries ..._ and search for _FastLED_. Click _Install_.

An example how to use the library is shown below:

```c++
#include "FastLED.h"
#define NUM_LEDS 10
#define LED_PIN 8

CRGB leds[NUM_LEDS];

void setup() {
  FastLED.addLeds<NEOPIXEL, LED_PIN>(leds, NUM_LEDS);
}

void loop() {
  leds[0].setRGB(0xFF, 0xFF, 0xFF); // sends pixel 0 the color white
  FastLED.show();
  delay(1000);

  leds[0].setRGB(0, 0, 0); // sends pixel 0 zero brightness
  FastLED.show();
  delay(1000);
}
```

The global ```FastLED``` is accessible in your sketch after including the ```FastLED.h``` library. See the library documentation on [Basic Usage](https://github.com/FastLED/FastLED/wiki/Basic-usage) and [Controlling LEDs](https://github.com/FastLED/FastLED/wiki/Controlling-leds).

Re-implement the last code example in _Method 1_ using the _FastLED_ library. Your code should like the example below:

<details>
  <summary>t3-basic-serial-protocol.ino</summary>
  <p>

```c++
#include "FastLED.h"
#define NUM_LEDS 10
#define LED_PIN 8

CRGB leds[NUM_LEDS];

void setup() {
  FastLED.addLeds<NEOPIXEL, LED_PIN>(leds, NUM_LEDS);
}

void loop() {
  leds[0].setRGB(0xFF, 0xFF, 0xFF); // sends pixel 0 the color white
  leds[1].setRGB(0x00, 0x00, 0xFF); // sends pixel 1 the color blue
  leds[2].setRGB(0xFF, 0x00, 0x00); // sends pixel 2 the color red
  leds[3].setRGB(0x00, 0xFF, 0x00); // sends pixel 3 the color green
  FastLED.show();
  delay(1000);

  leds[0].setRGB(0, 0, 0); // sends pixel 0 zero brightness
  leds[1].setRGB(0, 0, 0); // sends pixel 1 zero brightness
  leds[2].setRGB(0, 0, 0); // sends pixel 2 zero brightness
  leds[3].setRGB(0, 0, 0); // sends pixel 3 zero brightness
  FastLED.show();
  delay(1000);
}
```
  </p>
</details>

Having a library implement a protocol for you makes your project much easier - doesn't it?

## Summary

* You found the pin number of the conductor that connects the microcontroller to the LED strip
* You learned each LED in the strip uses the WS2812B control circuit
* You implemented a basic [protocol](https://en.wikipedia.org/wiki/Communication_protocol) to communicate with the WS2812B control circuit of each LED
* You implemented a [NOP](https://en.wikipedia.org/wiki/NOP_(code)) instruction in order to introduce a delay of 1 clock cycle in your code
* You replaced [digitalWrite()](https://www.arduino.cc/reference/en/language/functions/digital-io/digitalwrite/) with _Direct Port Manipulation_ so your protocol signals have nano-second precision
* You used the [FastLED](http://fastled.io/) library to control the LEDs which implements the basic protocol for you
