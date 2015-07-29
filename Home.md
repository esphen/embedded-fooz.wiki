### Spec

The application should do the following:
 - Listen to GPIO-ports for two buttons
 - Whenever input is detected, increment score kept in a file
 - Display score and fancy ascii things on a Text GUI in a terminal
 - Whenever score for one player reaches 7, curl to webapp REST API

We still need to figure out how to register players for the POST to REST API. Keyboard before/after play maybe?