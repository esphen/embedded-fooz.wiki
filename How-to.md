### Access GPIO

We can use [wiringPI](http://wiringpi.com/)

    $ cd
    $ git clone git://git.drogon.net/wiringPi
    $ cd wiringPi
    # ./build

then use the 'gpio' command:

    gpio mode 0 out
    gpio write 0 1