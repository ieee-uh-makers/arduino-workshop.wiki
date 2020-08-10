# Bit Banging
In a future tutorial, you will develop for a more powerful [ESP32 microcontroller](https://en.wikipedia.org/wiki/ESP32) designed by [EspressIf](https://www.espressif.com/). Many companies sell boards based on this microcontroller. An example of a board on the market is [here](https://www.amazon.com/HiLetgo-ESP-WROOM-32-Development-Microcontroller-Integrated/dp/B0718T232Z/). The ESP32 microcontroller runs at 160 MHz and has 520 KiB of RAM. In comparison, the Circuit Playground Express [microcontroller](https://www.microchip.com/wwwproducts/en/ATsamd21g18) runs at 48 MHz and has 32 KiB of RAM.

The Adafruit [Circuit Playground Library](https://github.com/adafruit/Adafruit_CircuitPlayground) you've been using only works on Circuit Playground Express boards. Rewrite the _Making a Blinky_ project in _Tutorial One_ so that you can control the LEDs without using the circuit playground library. You will do this using two by directly controlling the LEDs and then using the _FastLED_ library.

## Method 1

## Method 2

The _FastLED_ library works on many microcontroller boards and brands of RGB LED strips, including the [Adafruit NeoPixels](https://www.adafruit.com/category/168) LED strip.

An example how to use the library is shown below: