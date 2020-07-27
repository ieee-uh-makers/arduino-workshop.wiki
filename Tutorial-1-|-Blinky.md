# Making a Blinky

Make a Blinky toy using your arduino microcontroller board. In this workshop, your board will be the Adafruit Circuit Playground Express.

## Specifications

* Use C++ to code the project
* Use _Pixel 0_ of the [NeoPixels](https://www.adafruit.com/category/168) RGB LED strip integrated in the board for this toy. 
* _Pixel 0_ should turn red for 1 second and turn off for 1 second. This pattern should repeat forever.
* Use the clearPixels() and setPixelColor() functions of the [Adafruit Circuit Playground Library](https://github.com/adafruit/Adafruit_CircuitPlayground). Documentation on how to use the functions can be found in this [header file](https://github.com/adafruit/Adafruit_CircuitPlayground/blob/master/Adafruit_Circuit_Playground.h).

_NeoPixels_ is Adafruit's brand of LED strips. The Adafruit Circuit Playground library is poorly documented. A good library will document all the functions in a wiki or online knowledge base. This library just documents all functions in a header file.

## Creating a new Sketch in Arduino IDE

Run Arduino IDE.

### Creating a New Sketch for the First Time

If you haven't created a project or _sketch_ in the Arduino IDE, you'll see the _new sketch template_ shown below:

Save your file as _t1-blinky_. To do this, click _File > Save As_.

### Creating Another New Sketch

If you created a sketch before, the Arduino IDE will automatically open the last _sketch_ you worked on.

To create another new sketch, click File > New. Then save the sketch as _t1-blinky_.

## Accessing Your Saved Sketches

If your username is _jdoe_ you can find all your sketches in Windows at _C:\Users\jdoe\Documents\Arduino_.

## Understanding Your New Template Sketch

The _new template sketch_ looks like this:

```c++
void setup() {
  // put your setup code here, to run once:

}

void loop() {
  // put your main code here, to run repeatedly:

}
```

The code in the sketch is [C++](https://en.wikipedia.org/wiki/C%2B%2B). The Arduino IDE supports a subset of the [C++ Standard Library](https://en.wikipedia.org/wiki/C%2B%2B_Standard_Library) in your sketches.

The Arduino IDE does a lot of work to make your code upload and run on your microcontroller board so you don't have to. You are only responsible for filling these two empty functions: _setup()_, and _loop()_.

If you have code that needs to run just once, put it in the setup() function. If you have code that needs to run an infinite amount of times, put it in the loop function(). The Arduino IDE will make sure those functions are called as intended.

## Including the Circuit Playground Library

Arduino is popular to develop for because the community is rich in [libraries](https://www.learncpp.com/cpp-tutorial/a1-static-and-dynamic-libraries/) or packages of reusable code. This means you can save time implementing a feature in your project because someone has already done the work for you.

Include the Circuit Playground Library as shown below:

```c++
#include <Adafruit_CircuitPlayground.h>

void setup() {
  // put your setup code here, to run once:

}

void loop() {
  // put your main code here, to run repeatedly:

}
```

The _#include_ keyword is a [C++ Preprocessor Directive](https://www.tutorialspoint.com/cplusplus/cpp_preprocessor.htm) that takes the file name of the library as a parameter. In our case, the parameter is the header file _Adafruit_CircuitPlayground.h_. The _#include_ line tell the Arduino IDE to copy and paste the content of the [header file](https://github.com/adafruit/Adafruit_CircuitPlayground/blob/master/Adafruit_Circuit_Playground.h) into your sketch each time you click _upload_. The location of the line matters. Typically, your _#include_ lines are put at the topic of your project files. Behind the scenes, the Arduino IDE tries to find the matching file in your `C:\Program Files (x86)\Arduino\libraries` path.

## Filling in loop()

Fill in the _loop()_ function as shown below:

```c++
void loop() {
  Adafruit_CircuitPlayground cp;
  cp.begin();
  
  int pixel = 0; // pixel 0
  int r = 255; // red component
  int g = 0; // green component
  int b = 0; // blue component
  cp.setPixelColor(pixel, r, g, b);

  delay(1000); // milliseconds

  r = 0; // red component
  g = 0; // green component
  b = 0; // blue component
  cp.setPixelColor(pixel, r, g, b);

  delay(1000); // milliseconds
}
```

Click _Upload_. You should see _Pixel 0_, next to the _GND_ terminal board, blink every second.

We use the `Adafruit_CircuitPlayground cp` line to create an object that gives us access to the Circuit Playground library. The library has many functions such as:

* begin()
* readCap()
* redLED()
* slideSwitch()
* leftButton()
* rightButton()
* playTone()
* lightSensor()
* soundSensor()
* motionX()
* motionY()
* motionZ()
* temperature()
* temperatureF()
* colorWheel()
* sensorColor()
* isExpress()

The complete list of functions is documented in the [header file](https://github.com/adafruit/Adafruit_CircuitPlayground/blob/master/Adafruit_Circuit_Playground.h).