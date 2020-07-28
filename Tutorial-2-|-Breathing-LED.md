# Making a Breathing LED

Make a Breathing LED toy using your arduino microcontroller board.

## Specifications

* Use _Pixel 0_ of the NeoPixels RGB LED strip integrated in your board
* _Pixel 0_ must turn on and off based on a [duty cycle](https://en.wikipedia.org/wiki/Duty_cycle)
* When the _right_ button is pressed and released, the toy should change [duty cycle](https://en.wikipedia.org/wiki/Duty_cycle) options
* The toy must support 40%, 65%, and 90% duty cycle options
* The program must use a float variable called `dutyCycle` to track the active duty cycle
* The `dutyCycle` variable must hold a range of decimals between 0 - 1.0
* When the _left_ button is held down, _Pixel 0_ must have a "breath-in and breath-out" animation. How the animation is implemented is up to the designer
* When the _left_ button is released, _Pixel 0_ must turn on and off based on a duty cycle again

## 50% Duty Cycle

Create a new sketch and save it as 't2-breathing-led'.

Make the toy blink at 40% duty cycle. This means _Pixel 0_ is on 40% of the time and off 60% of the time.

```c++
#include <Adafruit_CircuitPlayground.h>

Adafruit_CircuitPlayground cp;

void setup() {
  cp.begin();
}

void loop() {  
  int pixel = 0; // pixel 0
  int r = 255; // red component
  int g = 0; // green component
  int b = 0; // blue component
  cp.setPixelColor(pixel, r, g, b);

  delay(800); // milliseconds

  r = 0; // red component
  g = 0; // green component
  b = 0; // blue component
  cp.setPixelColor(pixel, r, g, b);

  delay(1200); // milliseconds
}
```

Make the delay parameters variables that can be updated later:

```c++
#include <Adafruit_CircuitPlayground.h>

Adafruit_CircuitPlayground cp;

int dutyCycleOnDelay = 800; // milliseconds
int dutyCycleOffDelay = 1200; // milliseconds

void setup() {
  cp.begin();
}

void loop() {  
  int pixel = 0; // pixel 0
  int r = 255; // red component
  int g = 0; // green component
  int b = 0; // blue component
  cp.setPixelColor(pixel, r, g, b);

  delay(dutyCycleOnDelay);

  r = 0; // red component
  g = 0; // green component
  b = 0; // blue component
  cp.setPixelColor(pixel, r, g, b);

  delay(dutyCycleOffDelay);
}
```

Implement the same behavior using `dutyCycle` from the specifications:

```c++
#include <Adafruit_CircuitPlayground.h>

Adafruit_CircuitPlayground cp;

float dutyCycle = 0.4; // 50% duty cycle by default
int dutyCycleOnDelay = 2000 * dutyCycle; // milliseconds
int dutyCycleOffDelay = 2000 * (1 - dutyCycle); // milliseconds

void setup() {
  cp.begin();
}

void loop() {
  int pixel = 0; // pixel 0
  int r = 255; // red component
  int g = 0; // green component
  int b = 0; // blue component
  cp.setPixelColor(pixel, r, g, b);

  delay(dutyCycleOnDelay);

  r = 0; // red component
  g = 0; // green component
  b = 0; // blue component
  cp.setPixelColor(pixel, r, g, b);

  delay(dutyCycleOffDelay);
}
```

## Implement Duty Cycle Changing

```c++
#include <Adafruit_CircuitPlayground.h>

Adafruit_CircuitPlayground cp;

int dutyCycleDelay = 1000; // milliseconds

void setup() {
  cp.begin();
}

void loop() {  
  int pixel = 0; // pixel 0
  int r = 255; // red component
  int g = 0; // green component
  int b = 0; // blue component
  cp.setPixelColor(pixel, r, g, b);

  delay(dutyCycleDelay);

  r = 0; // red component
  g = 0; // green component
  b = 0; // blue component
  cp.setPixelColor(pixel, r, g, b);

  delay(dutyCycleDelay);
}
```