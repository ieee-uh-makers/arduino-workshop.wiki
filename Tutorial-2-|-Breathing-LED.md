# Making a Breathing LED

Make a Breathing LED toy using your arduino microcontroller board.

## Specifications

* Use _Pixel 0_ of the NeoPixels RGB LED strip integrated in your board
* _Pixel 0_ must turn on and off based on a [duty cycle](https://en.wikipedia.org/wiki/Duty_cycle)
* When the _right_ button is pressed and released, the toy should change duty cycles
* The toy must support 10%, 50%, and 90% duty cycles
* The program must use a float variable called `dutyCycle` to track the active duty cycle
* The `dutyCycle` must hold a range of decimals between 0 - 1.0
* The total of the on and off periods of the LED or the `dutyCyclePeriod` must equal 2000 milliseconds
* When the _left_ button is held down, _Pixel 0_ must have a "breath-in and breath-out" animation. How the animation is implemented is up to the designer
* When the _left_ button is released, _Pixel 0_ must turn on and off based on a duty cycle again

## 10% Duty Cycle

Create a new sketch and save it as _t2-breathing-led_.

Make the toy blink at 10% duty cycle. This means _Pixel 0_ is on 10% of the time and off 90% of the time.

Your code should be comparable to the code below:

<details>
  <summary>t2-breathing-led.ino</summary>
  <p>

```c++
#include <Adafruit_CircuitPlayground.h>

Adafruit_CircuitPlayground cp;

void setup() {
  cp.begin();
}

void loop() {  
  int pixel = 0; // pixel 0
  int r = 255;   // red component
  int g = 0;     // green component
  int b = 0;     // blue component
  cp.setPixelColor(pixel, r, g, b);

  delay(200); // milliseconds

  r = 0;
  g = 0;
  b = 0;
  cp.setPixelColor(pixel, r, g, b);

  delay(1800); // milliseconds
}
```
  </p>
</details>

Upload and test your code.

## Defining and Using: dutyCycleOnPeriod and dutyCycleOffPeriod

Add these lines above `setup()`:

```c++
int dutyCycleOnPeriod = 200;
int dutyCycleOffPeriod = 1800;
```

Update the [delay()](https://www.arduino.cc/reference/en/language/functions/time/delay/) functions to use `dutyCycleOnPeriod` and `dutyCycleOffPeriod`.

Your code should be comparable to the code below:

<details>
  <summary>t2-breathing-led.ino</summary>
  <p>

```c++
#include <Adafruit_CircuitPlayground.h>

Adafruit_CircuitPlayground cp;

int dutyCycleOnPeriod = 200;
int dutyCycleOffPeriod = 1800;

void setup() {
  cp.begin();
}

void loop() {
  int pixel = 0; // pixel 0
  int r = 255;   // red component
  int g = 0;     // green component
  int b = 0;     // blue component
  cp.setPixelColor(pixel, r, g, b);

  delay(dutyCycleOnPeriod);

  r = 0;
  g = 0;
  b = 0;
  cp.setPixelColor(pixel, r, g, b);

  delay(dutyCycleOffPeriod);
}
```
  </p>
</details>

## Defining and Using dutyCycle

Add above `dutyCycleOnPeriod` the lines below:

```c++
float dutyCycle = 0.1; // 10% duty cycle by default
int dutyCyclePeriod = 2000; // milliseconds
```

Calculate `dutyCycleOnPeriod` and `dutyCycleOffDelay` using `dutyCycle` and `dutyCyclePeriod`.

Your code should be comparable to the code below:

<details>
  <summary>t2-breathing-led.ino</summary>
  <p>

```c++
#include <Adafruit_CircuitPlayground.h>

Adafruit_CircuitPlayground cp;

float dutyCycle = 0.1; // 10% duty cycle by default
int dutyCyclePeriod = 2000; // milliseconds
int dutyCycleOnPeriod = dutyCyclePeriod * dutyCycle; 
int dutyCycleOffPeriod = dutyCyclePeriod * (1 - dutyCycle);

void setup() {
  cp.begin();
}

void loop() {
  int pixel = 0; // pixel 0
  int r = 255;   // red component
  int g = 0;     // green component
  int b = 0;     // blue component
  cp.setPixelColor(pixel, r, g, b);

  delay(dutyCycleOnPeriod);

  r = 0;
  g = 0;
  b = 0;
  cp.setPixelColor(pixel, r, g, b);

  delay(dutyCycleOffPeriod);
}
```
  </p>
</details>

Upload and test your code.

## Implementing Duty Cycle Changing

Recall from the specifications that "when the _right_ button is pressed and released, the toy should change duty cycles". The _right_ button is next to the _GND_ pad on the board.

You can use `cp.rightButton()` to detect the right button's status. The function returns `true` if the button is pressed and returns `false` if the button is not pressed. You'll need to use [conditional logic](https://en.wikipedia.org/wiki/Conditional_(computer_programming)) to determine the instant the button is released. An example of how to do this is shown below:

```c++
#include <Adafruit_CircuitPlayground.h>

Adafruit_CircuitPlayground cp;

bool isRightButtonPressedEarlier = false;

void resetRightButton() {
  isRightButtonPressedEarlier = false;
}

void onRightButtonReleased() {
  Serial.println("right button released!");
  resetRightButton();
}

void setup() {
  Serial.begin(115200);
  delay(2000); // prevents usb driver crash on startup for this specific board, do not omit this
  Serial.println("serial ready");
}

void loop() {
  if (cp.rightButton()) {
    isRightButtonPressedEarlier = true;
  }

  if ((!cp.rightButton()) && isRightButtonPressedEarlier) {
    onRightButtonReleased();
  }
}
```

Notice the [Serial](https://www.arduino.cc/reference/en/language/functions/communication/serial/) object in `updateDutyCyclePeriods()`. The _Serial_ object is a global variable accessible in every Arduino sketch. You want to use the _Serial_ object to see the updated duty cycle delays after the right button is released. The _Serial_ object uses [print](https://www.arduino.cc/reference/en/language/functions/communication/serial/print/) and [println](https://www.arduino.cc/reference/en/language/functions/communication/serial/println/) to send this info to the _Serial Monitor_ which can be found in _Tools > Serial Monitor_.

Modify the example to use your code from the previous section in order to implement duty cycle changing. Depending on your skill, your code may not closely resemble the code below:

<details>
  <summary>t2-breathing-led.ino</summary>
  <p>

```c++
#include <Adafruit_CircuitPlayground.h>

Adafruit_CircuitPlayground cp;

float dutyCycle = 0.1; // 10% duty cycle by default
int dutyCyclePeriod = 2000; // milliseconds
int dutyCycleOnPeriod = 0;
int dutyCycleOffPeriod = 0;

bool isRightButtonPressedEarlier = false;

void resetRightButton() {
  isRightButtonPressedEarlier = false;
}

void updateDutyCyclePeriods() {
  dutyCycleOnPeriod = dutyCyclePeriod * dutyCycle;
  dutyCycleOffPeriod = dutyCyclePeriod * (1 - dutyCycle);

  Serial.print("dutyCycleOnPeriod: ");
  Serial.println(dutyCycleOnPeriod);

  Serial.print("dutyCycleOffPeriod: ");
  Serial.println(dutyCycleOffPeriod);
}

void onRightButtonReleased() {
  Serial.println("right button released!");

  dutyCycle += 0.4;
  
  if (dutyCycle > 1.0) {
    dutyCycle = 0.1;
  }

  updateDutyCyclePeriods();
  resetRightButton();
}

void setup() {
  Serial.begin(115200);
  delay(2000); // prevents usb driver crash on startup for this specific board, do not omit this
  Serial.println("serial ready");

  cp.begin();

  updateDutyCyclePeriods();
}

void loop() {
  int pixel = 0; // pixel 0
  int r = 255;   // red component
  int g = 0;     // green component
  int b = 0;     // blue component
  cp.setPixelColor(pixel, r, g, b);

  delay(dutyCycleOnPeriod);

  r = 0;
  g = 0;
  b = 0;
  cp.setPixelColor(pixel, r, g, b);

  delay(dutyCycleOffPeriod);

  if (cp.rightButton()) {
    isRightButtonPressedEarlier = true;
  }

  if ((!cp.rightButton()) && isRightButtonPressedEarlier) {
    onRightButtonReleased();
  }
}
```
  <p>
</details>

Upload your sketch and test the duty cycle changing feature by clicking _right_ button. Is the feature responsive?

## Improving Duty Cycle Changing

If the code you uploaded is comparable to the code in the previous section, then your duty cycle changing feature is not responsive.

To help explain why, locate the lines of code below: 

```c++
int pixel = 0; // pixel 0
int r = 255;   // red component
int g = 0;     // green component
int b = 0;     // blue component
cp.setPixelColor(pixel, r, g, b);

delay(dutyCycleOnPeriod);

r = 0;
g = 0;
b = 0;
cp.setPixelColor(pixel, r, g, b);

delay(dutyCycleOffPeriod); // you have to hold the right button down up to 2 seconds to get passed this point!
```

You have to hold the _right_ button down and wait up to 2 seconds for the lines of code above to process before `cp.rightButton()` can get the button status.

The responsiveness can be improved by introducing the idea of [multitasking](https://en.wikipedia.org/wiki/Computer_multitasking) where many [tasks](https://en.wikipedia.org/wiki/Task_(computing)) or units of work are occurring over a period of time. You need to implement _multitasking_. We will cover two implementations of _multitasking_.

### First implementation

Use the `runTask()` function below to create your first implementation of multitasking:

```c++
void runTask(unsigned long& interval, void (*callback)(), unsigned long& nextRun) {
  if (nextRun < millis()) {
    callback();
    nextRun = millis() + interval;
  }
}
```

The function takes three parameters called `interval`, `callback`, and `nextRun`. The `interval` is how long the program should wait before calling the `callback` function again. The `callback` is the name of a function running a task. The `nextRun` is the next time in milliseconds your `callback` function be ran again. The function [millis()](https://www.arduino.cc/reference/en/language/functions/time/millis/) returns the number of milliseconds that passed since the microcontroller powered on.

An example of how to use `runTask()` is shown below:

```c++
unsigned long task1Interval = 1000; // runs every 1000 milliseconds
unsigned long task1NextRun = 0;
void task1() {
  Serial.println("task 1 is running ...");
  // if you wanted to you could change task1Interval from inside this task!
}

unsigned long task2Interval = 1000; // an interval of 0 would make the task run with no delay
unsigned long task2NextRun = 0;
void task2() {
  Serial.println("task 2 is running ...");
}

void runTask(unsigned long& interval, void (*callback)(), unsigned long& nextRun) {
  if (nextRun < millis()) {
    callback();
    nextRun = millis() + interval;
  }
}

void setup() {
  Serial.begin(115200);
  delay(2000); // prevents usb driver crash on startup for this specific board, do not omit this
  Serial.println("serial ready");
}

void loop() {
  runTask(task1Interval, task1, task1NextRun);
  runTask(task2Interval, task2, task2NextRun);
}
```

Modify the example to use your code from the previous section. Do this using 3 steps:

#### Step 1
Move global variables, functions, and [preprocessor directives](http://www.cplusplus.com/doc/tutorial/preprocessor/) from the previous section to the top of the example.

#### Step 2
Move the code for turning the led on and off into `task1()`. Do not use [delay()](https://www.arduino.cc/reference/en/language/functions/time/delay/) in `task1()` to control how long the light stays on or off. Instead, use [conditional](https://en.wikipedia.org/wiki/Conditional_(computer_programming)) logic to set `task1Interval` equal to `dutyCycleOnPeriod` or `dutyCycleOffPeriod` from inside `task1()`. Create a global _bool_ variable `isLightOff` that `task1()` can use to remember changes in the light status and update `task1Interval` correctly.

#### Step 3
Move the code for handling the duty cycle changing into `task2()`. Do not use `delay()` in `task2()`. Set `task2Interval` to 0 and do not change it.

Your implementation of multitasking should be comparable to the code below:

<details>
  <summary>t2-breathing-led.ino using the first implementation of multitasking</summary>
  <p>

```c++
#include <Adafruit_CircuitPlayground.h>

Adafruit_CircuitPlayground cp;

float dutyCycle = 0.1; // 10% duty cycle by default
int dutyCyclePeriod = 2000;
int dutyCycleOnPeriod = 0; // milliseconds
int dutyCycleOffPeriod = 0; // milliseconds

bool isRightButtonPressedEarlier = false;

void resetRightButton() {
  isRightButtonPressedEarlier = false;
}

void updateDutyCycleDelays() {
  dutyCycleOnPeriod = dutyCyclePeriod * dutyCycle; // milliseconds
  dutyCycleOffPeriod = dutyCyclePeriod * (1 - dutyCycle); // milliseconds

  Serial.print("dutyCycleOnPeriod: ");
  Serial.println(dutyCycleOnPeriod);

  Serial.print("dutyCycleOffPeriod: ");
  Serial.println(dutyCycleOffPeriod);
}

void onRightButtonReleased() {
  Serial.println("right button released!");

  dutyCycle += 0.4;
  
  if (dutyCycle > 1.0) {
    dutyCycle = 0.1;
  }

  updateDutyCyclePeriods();
  resetRightButton();
}

bool isLightOff = true;

unsigned long task1Interval = 0;
unsigned long task1NextRun = 0;
void task1() {
  isLightOff = !isLightOff;

  if (isLightOff) {
    int pixel = 0; // pixel 0
    int r = 255;   // red component
    int g = 0;     // green component
    int b = 0;     // blue component
    cp.setPixelColor(pixel, r, g, b);
    
    task1Interval = dutyCycleOnPeriod;
  } else {
    int pixel = 0;
    int r = 0;
    int g = 0;
    int b = 0;
    cp.setPixelColor(pixel, r, g, b);
    
    task1Interval = dutyCycleOffPeriod;
  }
}

unsigned long task2Interval = 0;
unsigned long task2NextRun = 0;
void task2() {
  if (cp.rightButton()) {
    isRightButtonPressedEarlier = true;
  }

  if ((!cp.rightButton()) && isRightButtonPressedEarlier) {
    onRightButtonReleased();
  }
}

void runTask(unsigned long& interval, void (*callback)(), unsigned long& nextRun) {
  if (nextRun < millis()) {
    callback();
    nextRun = millis() + interval;
  }
}

void setup() {
  Serial.begin(115200);
  delay(2000); // prevents usb driver crash on startup for this specific board, do not omit this
  Serial.println("serial ready");

  cp.begin();

  updateDutyCyclePeriods();
}

void loop() {
  runTask(task1Interval, task1, task1NextRun);
  runTask(task2Interval, task2, task2NextRun); // runs with no delay. alternatively, we could have called task2() directly
}
```
  </p>
</details>

### Second implementation

The first implementation has two problems. First, you are not able to use a `delay()` in your tasks or you will cause the program to stop executing any code until `delay()` is completed. This breaks your multitasking implementation. Second, `millis()` loops back to zero after about 40 days. This is because the function returns an `unsigned long` result which has a finite amount of bits to represent time.

Implement [true multitasking](https://www.freertos.org/implementation/a00004.html) using the [freertos](https://github.com/BriscoeTech/Arduino-FreeRTOS-SAMD21) library for Circuit Playground Express. The _rtos_ in _freertos_ stands for [real time operating system](https://en.wikipedia.org/wiki/Real-time_operating_system). Tasks are under the control of an operating system. Since _freertos_ is a multitasking operating system, it is responsible for running multiple [tasks](https://www.freertos.org/taskandcr.html) over a period of time.

The library needs to be installed in the Arduino IDE. To do this, click _Tools > Library Manager_. Then search for and install _FreeRTOS_SAMD21_. The library is a [port](https://en.wikipedia.org/wiki/Porting) of the [freertos](https://www.freertos.org/) project. You should use the project's documentation located [here](https://www.freertos.org/a00106.html) to understand the library's features.

An example of how to use the library is shown below:

```c++
#include <FreeRTOS_SAMD21.h>

TaskHandle_t task1Handle;

void task1(void* parameter) { // the parameter is not used in this example
  Serial.println("task 1 started");
  
  for (; ;) {
    Serial.println("task 1 is running ...");
    Serial.print("record minimum of free bytes in the stack: ");
    Serial.println(uxTaskGetStackHighWaterMark(task1Handle));
    vTaskDelay(1000); // Milliseconds. Use this instead of delay()
  }
}

TaskHandle_t task2Handle;

void task2(void* parameter) {
  Serial.println("task 2 started");
  
  for (; ;) {
    Serial.println("task 2 is running ...");
    Serial.print("record minimum of free bytes in the stack: ");
    Serial.println(uxTaskGetStackHighWaterMark(task1Handle));
    vTaskDelay(1000);
  }
}

void setup() {
  Serial.begin(115200);
  delay(2000); // Prevents usb driver crash on startup for this specific board, do not omit this
  Serial.println("serial ready");

  xTaskCreate(
    task1,         // Memory address of the task function . Alternatively, we could have passed &task1
    "task1",       // Name of the task
    256,           // Stack size of the task
    NULL,          // Parameter of the task
    1,             // Priority of the task
    &task1Handle); // Task handle to keep track of created task

  xTaskCreate(
    task2,         // Memory address of the task function. Alternatively, we could have passed &task2
    "task2",       // Name of the task
    256,           // Stack size of the task
    NULL,          // Parameter of the task
    1,             // Priority of the task
    &task2Handle); // Task handle to keep track of created task

  vTaskStartScheduler(); // Start the RTOS, this function will never return and will schedule the tasks.

  Serial.println("the scheduler failed!"); // Hopefully, this line never runs
}

void loop() {
  // Just put code here that doesn't use delay()
}
```

In this implementation, we don't have to worry about maintaining a variable like `task1NextRun` because the [freertos scheduler](https://www.freertos.org/implementation/a00005.html) handles this behind the scenes. We also get to implement a pause in our task that doesn't impact other tasks by calling [vTaskDelay()](https://www.freertos.org/a00127.html).

Look at the structure of `task1()`. You typically [implement](https://www.freertos.org/implementing-a-FreeRTOS-task.html) a _freertos_ task function to include an _infinite loop_ that never returns. If the function returns without deleting the task using [vTaskDelete()](https://www.freertos.org/a00126.html), the next time the _freertos scheduler_ runs the task the program will crash.  In `task1()` we implement an infinite loop using `for (; ;)`. Alternatively, we could have used `while (1)`. If you need the task to run some code once, put it before the infinite loop.

Use [xTaskCreate()](https://www.freertos.org/a00125.html) to add a task to the scheduler. In this example above, `xTaskCreate` is ran with a [task priority](https://www.freertos.org/RTOS-task-priority.html) of 1 which is just above the minimum of zero.

The _memory address of the task function_ is the memory address of the function you are using to implement your task. If your function is `task1()`, then passing `task1` or `&task1` will provide a [valid](https://stackoverflow.com/questions/6293403/in-c-what-is-the-difference-between-function-and-function-when-passed-as-a) memory address.

The _name of the task_ can be any value and is only used for debugging.

The _stack size of the task_ is a value you'll want to fine tune. Use [uxTaskGetStackHighWaterMark()](https://www.freertos.org/uxTaskGetStackHighWaterMark.html) to see if the stack is running out of free bytes to allocate space for sub-function calls and local variables. A stack size of 256 results in a task allocating 8192 bytes for the stack or _256 * 32 bits_ where _32 bits_ the width of the [processor register](https://en.wikipedia.org/wiki/Processor_register). If you were to set a stack size of 20000, your program would upload but fail to run. The board will indicate this failure by blinking the integrated LED `D13`. An example of how to print debugging information to fine tune the stack size can be found [here](https://github.com/BriscoeTech/Arduino-FreeRTOS-SAMD21/blob/master/examples/Basic_RTOS_Example/Basic_RTOS_Example.ino).

The _parameter of the task_ is the memory address of a variable you want to pass to your task function. The memory address should belong to a global variable or a variable created from [dynamic memory allocation](http://www.cplusplus.com/doc/tutorial/dynamic/).

The _priority of the task_ can be any positive integer greater than 0. [Priority](https://www.freertos.org/RTOS-task-priority.html) is useful because it lets you manage the limitations of your processor. For example, if the processor which the operating system is running on only has one [core](https://en.wikipedia.org/wiki/Multi-core_processor) then the system can only [run](https://www.freertos.org/RTOS-task-states.html) one task at any given time. If two tasks are about to [run](https://www.freertos.org/RTOS-task-states.html) at the same time, the scheduler will prefer to run the task with the highest priority first. You typically want to design your task to call [vTaskDelay()](https://www.freertos.org/a00127.html) to give other tasks a chance to run. Calling `vTaskDelay(0)` is [valid](https://www.freertos.org/FreeRTOS_Support_Forum_Archive/December_2012/freertos_vTaskDelay_0_vs_vTaskDelay_1_6518023.html).

The _task handle_ is data [structure](http://www.cplusplus.com/doc/tutorial/structures/) that holds information about your task. The information is used by the scheduler to know when to run your task. The _task handle_ is a [typedef](http://www.cplusplus.com/doc/tutorial/other_data_types/) for `struct tskTaskControlBlock*`. You can see the definition for _tskTaskControlBlock_ [here](https://github.com/BriscoeTech/Arduino-FreeRTOS-SAMD21/blob/master/src/tasks.c).

After you added your tasks, call [vTaskStartScheduler()](https://www.freertos.org/a00132.html) to start the scheduler.

Your implementation should be comparable to the code below:

<details>
  <summary>t2-breathing-led.ino using the second implementation of multitasking</summary>
  <p>

```c++
#include <FreeRTOS_SAMD21.h>
#include <Adafruit_CircuitPlayground.h>

Adafruit_CircuitPlayground cp;

float dutyCycle = 0.1; // 10% duty cycle by default
float dutyCyclePeriod = 2000; // milliseconds
int dutyCycleOnPeriod = 0; 
int dutyCycleOffPeriod = 0;

bool isRightButtonPressedEarlier = false;

void resetRightButton() {
  isRightButtonPressedEarlier = false;
}

void updateDutyCyclePeriods() {
  dutyCycleOnPeriod = dutyCyclePeriod * dutyCycle;
  dutyCycleOffPeriod = dutyCyclePeriod * (1 - dutyCycle);

  Serial.print("dutyCycleOnPeriod: ");
  Serial.println(dutyCycleOnPeriod);

  Serial.print("dutyCycleOffPeriod: ");
  Serial.println(dutyCycleOffPeriod);
}

void onRightButtonReleased() {
  Serial.println("right button released!");

  dutyCycle += 0.4;
  
  if (dutyCycle > 1.0) {
    dutyCycle = 0.1;
  }

  updateDutyCyclePeriods();
  resetRightButton();
}

TaskHandle_t task1Handle;
void task1(void* parameter) {
  Serial.println("task 1 started");
  
  for (; ;) {
    int pixel = 0; // pixel 0
    int r = 255;   // red component
    int g = 0;     // green component
    int b = 0;     // blue component
    cp.setPixelColor(pixel, r, g, b);
  
    vTaskDelay(dutyCycleOnPeriod);

    pixel = 0;
    r = 0;
    g = 0;
    b = 0;
    cp.setPixelColor(pixel, r, g, b);
      
    vTaskDelay(dutyCycleOffPeriod);
  }
}

TaskHandle_t task2Handle;
void task2(void* parameter) { // the parameter is unused
  Serial.println("task 2 started");
  
  for (; ;) {
    if (cp.rightButton()) {
      isRightButtonPressedEarlier = true;
    }

    if ((!cp.rightButton()) && isRightButtonPressedEarlier) {
      onRightButtonReleased();
    }
  }
}

void setup() {
  Serial.begin(115200);
  delay(2000); // prevents usb driver crash on startup for this specific board, do not omit this
  Serial.println("serial ready");

  cp.begin();
  
  updateDutyCyclePeriods();

  xTaskCreate(
    task1,         // Task function
    "task1",       // Name of task
    256,           // Stack size of task.
    NULL,          // Parameter of the task
    1,             // Priority of the task
    &task1Handle); // Task handle to keep track of created task
    
  xTaskCreate(
    task2,         // Task function
    "task2",       // Name of task
    256,           // Stack size of task.
    NULL,          // Parameter of the task
    1,             // Priority of the task
    &task2Handle); // Task handle to keep track of created task

  vTaskStartScheduler(); // Start the RTOS, this function will never return and will schedule the tasks.
}

void loop() {
  // Just put code here that doesn't call delay()
}
```
  </p>
</details>

## Implementing Breathing

Recall from the specification 'when the _left_ button is held down, _Pixel 0_ must have a "breath-in and breath-out" animation'. What the animation looks like is up to you to decide. The _left_ button is near the _3.3V_ pad on the board. Also recall "when the _left_ button is released, _Pixel 0_ must turn on and off based on a duty cycle again".

You can use `cp.leftButton()` to detect the right button's status. The function returns `true` if the button is pressed and returns `false` if the button is not pressed. You'll need to use [conditional logic](https://en.wikipedia.org/wiki/Conditional_(computer_programming)) to determine the instant the button is released. An example of conditional logic is shown in _Implementing Duty Cycle Changing_.

Implement breathing. Use `cp.setBrightness(level)` to set the brightness of the LED strip where level must be an integer between 0 and 255. A `maxBrightness` level half of 255 is recommended since the LED can get uncomfortably bright. The default brightness level of the LED strip is 20. You may create as many tasks as you'd like to implement your animation.

Your code should be comparable to the code below:

<details>
  <summary>breathing-led.ino</summary>
  <p>

```c++
#include <FreeRTOS_SAMD21.h>
#include <Adafruit_CircuitPlayground.h>

Adafruit_CircuitPlayground cp;

float dutyCycle = 0.1; // 10% duty cycle by default
float dutyCyclePeriod = 2000; // milliseconds
int dutyCycleOnPeriod = 0; 
int dutyCycleOffPeriod = 0;

int breatheAnimationPeriod = 3000; // milliseconds. a 'breath in' or 'breath out' animation will take this long
int breatheTime = 0; // tracks where your animation is at within the period
int normalBrightness = 20;
int brightness = 0; // a value between 0 and 255
int maxBrightness = 127;
float breathEquationTimeConstant = 0.9; // must be a positive number. you can fine tune the animation with this
bool isBreathingIn = true;

bool isRightButtonPressedEarlier = false;
bool isLeftButtonPressedEarlier = false;

void resetRightButton() {
  isRightButtonPressedEarlier = false;
}

void resetLeftButton() {
  isLeftButtonPressedEarlier = false;
}

void updateDutyCyclePeriods() {
  dutyCycleOnPeriod = dutyCyclePeriod * dutyCycle;
  dutyCycleOffPeriod = dutyCyclePeriod * (1 - dutyCycle);

  Serial.print("dutyCycleOnPeriod: ");
  Serial.println(dutyCycleOnPeriod);

  Serial.print("dutyCycleOffPeriod: ");
  Serial.println(dutyCycleOffPeriod);
}

void onRightButtonReleased() {
  Serial.println("right button released!");

  dutyCycle += 0.4;
  
  if (dutyCycle > 1.0) {
    dutyCycle = 0.1;
  }

  updateDutyCyclePeriods();
  resetRightButton();
}

void onLeftButtonReleased() {
  Serial.println("left button released!");

  breatheTime = 0;
  isBreathingIn = true;
  cp.setBrightness(breathInBrightness(normalBrightness));

  resetLeftButton();
}

TaskHandle_t task1Handle;

void task1(void* parameter) {
  Serial.println("task 1 started");
  
  for (; ;) {
    if (cp.leftButton()) {
      vTaskDelay(0); // let another task run
      continue; // start the loop from the top again
    }
    
    int pixel = 0; // pixel 0
    int r = 255;   // red component
    int g = 0;     // green component
    int b = 0;     // blue component
    cp.setPixelColor(pixel, r, g, b);
  
    vTaskDelay(dutyCycleOnPeriod);

    pixel = 0;
    r = 0;
    g = 0;
    b = 0;
    cp.setPixelColor(pixel, r, g, b);
      
    vTaskDelay(dutyCycleOffPeriod);
  }
}

TaskHandle_t task2Handle;

void task2(void* parameter) { // the parameter is unused
  Serial.println("task 2 started");
  
  for (; ;) {
    if (cp.rightButton()) {
      isRightButtonPressedEarlier = true;
    }

    if ((!cp.rightButton()) && isRightButtonPressedEarlier) {
      onRightButtonReleased();
    }
  }
}


TaskHandle_t task3Handle;

void task3(void* parameter) { // the parameter is unused
  Serial.println("task 3 started");

  for (; ;) {
    if (cp.leftButton()) {
      isLeftButtonPressedEarlier = true;
    }

    if ((!cp.leftButton()) && isLeftButtonPressedEarlier) {
      onLeftButtonReleased();
    }
  }
}

// tms is the time in milliseconds
// returns a value between 0 and maxBrightness
int breathInBrightness(int tms) {
  // convert millisconds to seconds.
  // notice if we do not divide tms by a float, we will get zero.
  float t = tms / 1000.0; 
  return ( 1 - exp(-t / breathEquationTimeConstant) ) * maxBrightness;
}

// tms is the time in milliseconds
// returns a value between 0 and maxBrightness
int breathOutBrightness(int tms) {
  // convert millisconds to seconds.
  // notice if we do not divide tms by a float, we will get zero.
  float t = tms / 1000.0; 
  return exp(-t / breathEquationTimeConstant) * maxBrightness;
}

TaskHandle_t task4Handle;

void task4(void* parameter) { // the parameter is unused
  Serial.println("task 4 started");

  for (; ;) {
    if (cp.leftButton()) {
      int pixel = 0; // pixel 0
      int r = 255;   // red component
      int g = 0;     // green component
      int b = 0;     // blue component
      cp.setPixelColor(pixel, r, g, b);
      
      int brightness = 0;
      if (isBreathingIn) {
        brightness = breathInBrightness(breatheTime);
      } else {
        brightness = breathOutBrightness(breatheTime);
      }

      Serial.print("new brightness: ");
      Serial.println(brightness);
      cp.setBrightness(brightness);

      if (breatheTime > breatheAnimationPeriod) {
        isBreathingIn = !isBreathingIn;
        breatheTime = 0;
      }

      int increment = breatheAnimationPeriod / maxBrightness;
      breatheTime += increment;
      vTaskDelay(increment);
    } else {
      vTaskDelay(0);
    }
  }
}

void setup() {
  Serial.begin(115200);
  delay(2000); // prevents usb driver crash on startup for this specific board, do not omit this
  Serial.println("serial ready");

  cp.begin();
  
  updateDutyCyclePeriods();

  xTaskCreate(
    task1,         // Task function
    "task1",       // Name of task
    256,           // Stack size of task.
    NULL,          // Parameter of the task
    1,             // Priority of the task
    &task1Handle); // Task handle to keep track of created task
    
  xTaskCreate(
    task2,         // Task function
    "task2",       // Name of task
    256,           // Stack size of task.
    NULL,          // Parameter of the task
    1,             // Priority of the task
    &task2Handle); // Task handle to keep track of created task

  xTaskCreate(
    task3,         // Task function
    "task3",       // Name of task
    256,           // Stack size of task.
    NULL,          // Parameter of the task
    1,             // Priority of the task
    &task3Handle); // Task handle to keep track of created task

  xTaskCreate(
    task4,         // Task function
    "task4",       // Name of task
    512,           // Stack size of task.
    NULL,          // Parameter of the task
    1,             // Priority of the task
    &task4Handle); // Task handle to keep track of created task

  vTaskStartScheduler(); // Start the RTOS, this function will never return and will schedule the tasks.
}

void loop() {
  // Just put code here that doesn't call delay()
}
```

The code adds two tasks called `task3()` and `task4()` where `task3()` is responsible for calling `onLeftButtonReleased()` and `task4() is responsible for the breathing animation while the _left_ button is held down.

The code above uses [exp()](http://www.cplusplus.com/reference/cmath/exp/) to create an interesting non-linear breathing animation similar to a capacitor charging or discharging.
  </p>
</details>

## Challenge

Create a unique animation when the _right_ and _left_ buttons are held down.

## Summary

* You configured an LED's color using `cp.setPixelColor()`
* You [duty cycled](https://en.wikipedia.org/wiki/Duty_cycle) the current to an LED
* You read the status of a button using `cp.rightButton()` and `cp.leftButton()`
* You used [Serial.print](https://www.arduino.cc/reference/en/language/functions/communication/serial/print/) and [Serial.println](https://www.arduino.cc/reference/en/language/functions/communication/serial/println/) to print debug information to the Arduino IDE _Serial Monitor_.
* You learned calling [delay()](https://www.arduino.cc/reference/en/language/functions/time/delay/) in one feature can adversely affect other features your program is suppose to service at all times
* You implemented basic multitasking using [millis()](https://www.arduino.cc/reference/en/language/functions/time/millis/) as a clock
* You used [function pointers](https://www.geeksforgeeks.org/function-pointer-in-c/) to run [callback functions](https://en.wikipedia.org/wiki/Callback_(computer_programming)) that were passed as parameters to your code
* You implemented true multitasking using the [freertos](https://www.freertos.org/) library
* You added tasks to the _freertos scheduler_ using [xTaskCreate()](https://www.freertos.org/a00125.html)
* You paused your task using [vTaskDelay()](https://m.freertos.org/a00127.html) to let other tasks run
* You started the scheduler using [vTaskStartScheduler()](https://www.freertos.org/a00132.html)
* You configured the LED strip's brightness using `cp.setBrightness()`
