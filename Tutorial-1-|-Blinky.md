# Making a Blinky

Make a Blinky toy using your arduino microcontroller board. In this workshop, your board will be the Adafruit Circuit Playground Express. An overview of the board's features can be found [here](https://learn.adafruit.com/adafruit-circuit-playground-express).

## Specifications

* Use C++ to code the project
* Use _Pixel 0_ of the [NeoPixels](https://www.adafruit.com/category/168) RGB LED strip integrated in your board
* _Pixel 0_ should turn red for 1 second and turn off for 1 second. This pattern should repeat forever
* Use the setPixelColor() function of the [Adafruit Circuit Playground Library](https://github.com/adafruit/Adafruit_CircuitPlayground). Documentation on how to use the functions can be found in this [header file](https://github.com/adafruit/Adafruit_CircuitPlayground/blob/master/Adafruit_Circuit_Playground.h)

_NeoPixels_ is Adafruit's brand of LED strips. Your board comes with 10 [LEDs](https://en.wikipedia.org/wiki/Light-emitting_diode). Adafruit calls each LED a _pixel_. The pixels support the RGB [color model](https://en.wikipedia.org/wiki/RGB_color_model) where red is R, green is G, and B is blue.

The Adafruit Circuit Playground library is poorly documented. A good library will document all the functions in a wiki or an online knowledge base. This library just documents all functions in a header file.

## Creating a new Sketch in Arduino IDE

Run Arduino IDE.

### Creating a New Sketch for the First Time

If you haven't created a program or _sketch_ in the Arduino IDE, you'll see the _new sketch template_ shown below:

![New Sketch Template](https://github.com/ieee-uh-makers/arduino-workshop/blob/master/images/t1-img0.PNG)

Save your file as _t1-blinky_. To do this, click _File > Save As_.

Programs that you write in the Arduino IDE are called _sketches_.

### Creating Another New Sketch

If you created a sketch before, the Arduino IDE will automatically open the last _sketch_ you worked on.

To create another new sketch, click File > New. Then save the sketch as _t1-blinky_.

## Accessing Your Saved Sketches

If your username is _jdoe_ you can access your sketches in Windows at _C:\Users\jdoe\Documents\Arduino_. Your sketches are stored in project folders named after your sketch. Notice your sketches have the `.ino` extension.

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
  cp.setPixelColor(pixel, r, g, b); // we specify the pixel number and RGB component values

  delay(1000); // milliseconds

  r = 0; // red component
  g = 0; // green component
  b = 0; // blue component
  cp.setPixelColor(pixel, r, g, b); // alternatively you could use cp.clearPixels() to turn all the pixels off

  delay(1000); // milliseconds
}
```

Click _Upload_. You should see _Pixel 0_, next to the _GND_ terminal board, blink every second.

You use the `Adafruit_CircuitPlayground cp` line to create an object that gives us access to functions in the Circuit Playground library. The complete list of functions is documented in the [header file](https://github.com/adafruit/Adafruit_CircuitPlayground/blob/master/Adafruit_Circuit_Playground.h).

You use the `cp.begin()` line to set default options and run setup tasks belonging to the library. When you use this library, you are responsible for calling this function first before calling any other function in the library.

You use the `cp.setPixelColor(pixel, r, g, b)` line to pick what pixel you want to update and the [RGB](https://en.wikipedia.org/wiki/RGB_color_model) color the pixel should be. Valid values for `pixel` range from 0 to 10. The parameters `r`, `g`, and `b` stand for are the RGB triplet color components. Valid component values range from 0 to 255. You use RGB (255, 0, 0) to set the pixel red. You use RGB (0, 0, 0) to turn the pixel off.

You use `delay(1000)` so that the pixel stays on or off for 1 second. The microcontroller will not process the next line until the delay is complete.

## Optimizing Peformance

If you see how `begin()` is [implemented](https://github.com/adafruit/Adafruit_CircuitPlayground/blob/master/Adafruit_CircuitPlayground.cpp), you'll see the function involves a lot of lines of code for the microcontroller to process. The lines `Adafruit_CircuitPlayground cp` and `begin()` only need to be ran once so you can use `cp.setPixelColor()`.

Update the your sketch as shown:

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

  delay(1000); // milliseconds

  r = 0; // red component
  g = 0; // green component
  b = 0; // blue component
  cp.setPixelColor(pixel, r, g, b);

  delay(1000); // milliseconds
}
```

You move line `Adafruit_CircuitPlayground cp` line into the [global scope](https://en.wikipedia.org/wiki/Scope_(computer_science)#Global_scope) of the sketch in order for the `cp` object to persist even after setup() and loop() is ran.

You move `cp.begin()` to `setup()` so that way the library is initialized just once.

Some libraries can have an initialization function like `cp.begin()` that is so poorly written it has a [memory leak](https://en.wikipedia.org/wiki/Memory_leak) each time the function is ran. As a precaution, try to initialize the library just once and reuse the object representing the library as shown in `loop()` above.

## Final Code Review

Make sure your code looks like this:

<details>
  <summary>t1-blinky.ino</summary>
  <p>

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

  delay(1000); // milliseconds

  r = 0; // red component
  g = 0; // green component
  b = 0; // blue component
  cp.setPixelColor(pixel, r, g, b);

  delay(1000); // milliseconds
}

```
  </p>
</details>

## Challenge

Make an animation using _pixels_ 0 to 9. You can use a [for loop](https://www.w3schools.com/cpp/cpp_for_loop.asp) to write compact code. You can use this RGB [color picker](https://www.rapidtables.com/web/color/RGB_Color.html) to find interesting colors to use.

## Summary

* You learned how to create a new _sketch_ or project
* You used `setPixelColor()` to set a pixel or LED to a color and then turn it off
* You used `delay()` to make the microcontroller pause before executing the next line of code
* You learned to reuse an object in _loop()_ order to avoid calling a time expensive initialization function

