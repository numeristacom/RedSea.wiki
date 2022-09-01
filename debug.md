# debug.inc.php

The debug library contains processes to display program flow, debug information and fatal error management.

It contains static class providing debug reporting services to the RedSea library and is also usable in any custom code that implements the RedSea class library.

The libray contains one class: ``debug``.

## ``debug`` class

### Definition

- Namespace: RedSea
- File: ``inc/debug.inc.php``

Encapsulates all the class methods.

> All class methods and properties are static so this class does not require instantiation.

## debug::flow() static method

### Definition

- Namespace: RedSea
- File: ``inc/debug.inc.php``

isplays program flow. When no arguments are provided, it can be used to trace through program execution by outputting the calling function/method's name, file and line number. If parameters are set then these details will be output too.

> ``RedSea\debug::flow()``

> ``RedSea\debug::flow(optional $message, $optional $extraData, optional $backupTraceLevels = 0, optional $returnFlow = false)``

### Parameters

#### No parameters set
If no parameters are set, and debug mode is enabled, then the static class will just return the name and line of the function that called ``debug::flow()``

#### optional string ``$message``

Defines a string to display as an error message along with program flow.

#### optional mixed ``$extraData``

Extra information to be displayed as a response. This information may be scalar (strings, integers) or superscalar (arrays, objects...) that would.

#### optional mixed ``$backupTraceLevels`` default ``0``

This value sets how far back flow needs to check in the stack trace to get to obtain the source calling function or method, as some of the calls may be indirect throughout the library.

By default the value is ``0``meaning it will take the details of the immediately previous function or method from the stack trace to display the calling details. 

#### optional boolean ``$returnFlow`` default `false``

Indicates to the method if the program flow data is to be directly output to screen/browser or returned as a string to a calling function.

This is useful when you want to capture debug flow information, but want to log the details to a logfile or system log, rather than display directly to screen.

### Returns

if the optional ``$returnFlow = true``then the debug data will be returned.

If the value is set to ``false`` (which is the default value), then the debug details will be directly output to the page, otherwise details will be returned to the calling function.

### Examples

#### Viewing program flow

Calling ``flow()`` from a function called ``myFunction();`` from a file called ``test.php`` that includes the debug library set to a debug level other than 0:

> ```RedSea\debug::$debugLevel = 1;``.
> ```RedSea\debug::flow();```

Will output to screen the indication that the function ``myFunction()`` called ``flow()``from line 9 of the file ``test.php``

> ```myFunction() - /pat/to/test/test.php:9```

If the debug level was set to 0, then no program flow will be displayed.



