# The Timer library:

- Namespace: ``RedSea``
- File Path: ``inc/timer.inc.php``

## ``timer`` class

The ``timer`` class defines 3 static methods:

|Static method|Description|
|------|-----------|
|``RedSea\timer::startTimer()``|Logs the system time when the method was called|
|``RedSea\timer::getElapsedTime()``|Returns the current different in microseconds from when ``startTimer()`` was called|
|``RedSea\timer::stopTimer()``|Returns the time in microseconds from when ``startTimer()`` was called, and resets the static timer properties|


