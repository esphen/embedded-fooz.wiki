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

![Circut diagram](http://www.elinux.org/images/4/49/Input_button.png)

Watch [this](https://www.youtube.com/watch?v=Bqk6M_XdIC0). Code is in python, but electronics are the same.