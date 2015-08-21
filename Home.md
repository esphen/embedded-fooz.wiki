### Spec

The application should do the following:
 - Support Debian Wheezy / Jessie
 - Listen to GPIO-ports for two [IR breakbeam sensors](https://learn.adafruit.com/ir-breakbeam-sensors/overview)
 - Whenever input is detected, increment score kept in a file
 - Display score and fancy ascii things on a Text GUI in a terminal
 - Whenever score for one player reaches 7, a player is the winner, ~~and curl result to webapp REST API~~ (maybe implement later)