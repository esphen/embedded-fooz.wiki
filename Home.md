### Spec

The application should do the following:
 - Support Debian Wheezy / Jessie
 - Listen to GPIO-ports for two [huge buttons](http://www.modmypi.com/raspberry-pi/hacking-and-prototyping/buttons-and-switches/massive-arcade-button-100mm-red/?limit=100)
 - Whenever input is detected, increment score kept in a file
 - Display score and fancy ascii things on a Text GUI in a terminal
 - Whenever score for one player reaches 7, curl to webapp REST API

We still need to figure out how to register players for the POST to REST API. Keyboard before/after play maybe?