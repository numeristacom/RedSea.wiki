# File ``inc/timer.inc.php``

This file contains a series of static methods to manage timing counters that can be used to time parts of your code execution, based of the PHP ``microtime()`` function.

- Namespace: ``RedSea``
- File Path: ``inc/timer.inc.php``

## ``timer`` class

The ``timer`` class defines 3 static methods:

|Static method|Description|
|------|-----------|
|``RedSea\timer::startTimer()``|Logs the system time when the method was called|
|``RedSea\timer::getElapsedTime()``|Returns the current different in microseconds from when ``startTimer()`` was called|
|``RedSea\timer::stopTimer()``|Returns the time in microseconds from when ``startTimer()`` was called, and resets the static timer properties|


