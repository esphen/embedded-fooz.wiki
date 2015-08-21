### Access GPIO

We can use [wiringPI](http://wiringpi.com/)

    $ cd
    $ git clone git://git.drogon.net/wiringPi
    $ cd wiringPi
    # ./build

then use the 'gpio' command:

    gpio mode 0 input (Put pin 0 into read mode)
    gpio read 0 (Returns 0 or 1 that represents current logic level of pin)

### Wiring

> ![Circut diagram](http://www.elinux.org/images/4/49/Input_button.png)
>
> **From [elinux.org](http://www.elinux.org/RPi_GPIO_Interface_Circuits#Buttons_and_switches)**
>
> A simple pushbutton or switch is very easy to connect to a GPIO, as shown above. When the button is pressed (or the switch is closed) the GPIO input will be '0'. When it is released (or the switch is opened) the GPIO will be '1'. R1 is a pull-up resistor, which "pulls" the GPIO input to 3.3V when the switch is open. 

Also watch [this](https://www.youtube.com/watch?v=Bqk6M_XdIC0). Code is in python, but electronics are the same.

For IR breakbeam, the principle is a bit more complex, [but pretty much the same](https://learn.adafruit.com/ir-breakbeam-sensors/overview).

### TUI (Text UI)

Less sure what we should do here. Does not look like there is an easy way to use ncurses outside of C. Suggestions welcome. Some options:
 
 - [bashsimplecurses](https://github.com/metal3d/bashsimplecurses)
 - [tui](https://github.com/sri-arjuna/tui)
 - [Dialog for entering users](http://invisible-island.net/dialog/dialog.html)
 - [Newt](https://en.wikipedia.org/wiki/Newt_%28programming_library%29). Don't think we can use it in BASH, put it in there for fun :)