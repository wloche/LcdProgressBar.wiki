# What is LcdProgressBar?

# Dependences
The LCD display must be previously initialized. This library uses LiquedCrystal library for displaying.

# Expected result
![LcdProgressBar Demo](https://github.com/wloche/LcdProgressBar/blob/master/extras/LcdProgressBar-2s.gif)
[Video on Youtube](https://youtu.be/3SRARTk7fZY)

# Example
Refer to full example: [examples/Timer/Timer.ino](https://github.com/wloche/LcdProgressBar/blob/master/examples/Timer/Timer.ino). What you need is extracted bellow:

## includes
```c++
#include <LiquidCrystal.h>
#include <LcdProgressBar.h> //## Include this lib
```

## Initializations
```c++
LiquidCrystal lcd(12, 11, 5, 4, 3, 2);
LcdProgressBar lpg(&lcd, 1, 16);
```

## Initializing the progress bar
```c++
void initLpg()
{
  //-- start time
  startedMillis = millis();

  //-- Set min and max values
  lpg.setMinValue(startedMillis);
  lpg.setMaxValue(startedMillis + duration);
}
```

## Drawing the progress bar
```c++
  //-- draw progress bar
  lpg.draw(currentMillis); //### lpg.drawValue(currentMillis); can be used also
```

# Authors and Contributors
@wloche

#Support or Contact
@wloche
