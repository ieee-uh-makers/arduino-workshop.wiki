# Making a Blinky

Make a Blinky toy using your arduino microcontroller board. In this workshop, your board will be the Adafruit Circuit Playground Express.

## Specifications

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

#### Accessing Your Saved Sketches

If your username is _jdoe_ you can find all your sketches in Windows at _C:\Users\jdoe\Documents\Arduino_.

#### Understanding Your New Template Sketch

The _new template sketch_ looks like this:

```c++
void setup() {
  // put your setup code here, to run once:

}

void loop() {
  // put your main code here, to run repeatedly:

}
```

The Arduino IDE does a lot of work to make your code upload and run on your microcontroller board so you don't have to. You are only responsible for filling these two empty functions: _setup()_, and _loop()_.

If you have code that needs to run just once, put it in the setup() function. If you have code that needs to run an infinite amount of times, put it in the loop function(). The Arduino IDE will make sure those functions are called as intended.
