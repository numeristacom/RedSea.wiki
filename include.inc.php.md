# File ``include.inc.php``

Path: ``redsea.inc.php``

This file sets up the RedSea-specific constants for both command line or webserver use. As the application works both on the command line and to be integrated in a webserver, the library needs to define functionality for both environments.

## Constants

### Line and environment management

|Constant|Meaning|Command Line|Web Server|
|--------|-------|------------|----------|
|``RS_EOL``|End Of Line|Uses the ``PHP_EOL``internal PHP constant, allowing different end of line characters on Windows or *nix|HTML ``<br>`` tag|
|``RS_HR``|Horizonal Rule|A string of 70 ``-``symbols|HTML ``<HR>``tag|
|``RS_CLI``|Command line flag|Constant is set to TRUE|Constant is set to FALSE|

### Other constants
|Constant|Meaning|
|--------|-------|
|``RS_CACHE``|Path to cache file |

## Loading of library files

Once the constants are defined, the file will load the rest of the libraries.

All the library files have a link to the ``inc\debug.inc.php`` so you must always load this file. You can load some or all of the others depending on your needs.

Note that if you include the ``inc/db.inc.php``, you must include ``inc/string.inc.php`` library as there are shared dependencies.
