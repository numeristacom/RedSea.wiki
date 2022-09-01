# RedSea

A templating library helping you to seperate PHP code and HTML content, simplify MariaDB/SQLite database access, manage HTML form elements from PHP, and a simple caching library.

## History

RedSea in different variations has been used by me personally since 2005 where I was working to create a templating system for a new website where the graphics designer knew nothing about coding, and I didn't want to spend too long integrating code into his pages ( _especially after looking at the internal code of Wordpress templates... although today, I'm not sure my libraries are much better :)_ )

The end result, was RedSea, taken from the story of the parting of the Red Sea, my system seperates code from HTML content, and attempts to help bridge the gap by allowing PHP generation of HTML elements that can be added by placeholders, and can use pre-defined blocks of raw HTML lifted from DIV's in one file, and placed in specific DIV's in another.

## Features

- [[A general loader file|include]] that by default loads all the libraries, and also sets constants to allow the library to work in a webserver or command line environment.
- [[A templating integration library|template]], allwing you to link HTML templates with PHP logic
- [[An HTML form generation engine|html]], allowing the custom creation of HTML form controls
- [[A static string helper library|string]], notably to help with SQL escaping, an HTML generating library that allows the generation of almost any HTML form element directly from PHP, which can then be loaded into the template,
- [[A debug library|debug]] that can display program flow when debug mode is enabled (the display may not be pretty, but gives you details about what is being executed in the library, and can be configured to provide detailed stack traces when required
- [[A database helper library|db]], based on PHP Data Objects, that tries to make reading and writing to MariaDB and SQLite databases easier, including a "full record" system that allows reading and writing to a single table record, respecting the data structure, and neutralising SQL injections.
- **In Alpha:** [[A caching library|cache]], that allows the template system to be bypassed and pull a pre-rendered version of a page from local storage/
- [[A timer library|timer]] that allows you to time parts of your code execution with 2 static method calls.
- [[A stand-alone PHP test suite|test suites]] that displays what the library can do, for demonstration and live research purposes.

The code is fully documented using the PHPdoc/Javadoc structure, and the code is designed to be easy to understand, with inline comments that explain any strange or "hairy" parts.

The cache library needs further testing, but you can probably make better performance gains using PHP-FPM or Memcache where possible depending on your hosting platform.

## Performance

The code has been designed for performance in mind, but there are some code-heavy methods, including the "single record" manipulation classes, where the added ease of letting the library do field, error and type checking comes at a cost of a lot of processing code. This is ideally suited for backoffice data entry allowing simple read/write and update to specific database records, without requiring direct access to SQL (although you can use the SQL intervaces of the DB connection class, or just use PDO directly outside the library if you want.

All of the classes make a call to a ``debug::flow()`` method that displays class execution, depending on your set debug level. For high-performance sites, these calls can be removed, and it will have no effect on program execution.

There are some library dependancies, for example, all the classes make use of the debug class for consistant error reporting, crash reporting, and the string class for consistant string manipulation, especially SQL escaping.