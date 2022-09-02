# Include file ``inc/form.inc.php``

The HTML form linked tags can be quite complex, and as such this library contains multiple classes, and one common PHP trait to enable non-inheritance based inclusion of common code into each class.

This library contains the following elements:
- ``input`` class
- ``label`` class
- ``select`` class
- ``option`` class
- ``textarea`` class
- ``button`` class
- ``GlobalPropertiesAndAttributes`` class, containing static methods used by the other classes in the library
- ``commonHTMLProperties`` trait, which is called by a ``use commonHTMLProperties`` call in most of the other classes in the library, integrating common HTML property and event management, but without using inheritance. 

## ``input`` class

### Definition

- Namespace: RedSea
- File: ``inc/debug.inc.php``

Description of the method or class

```
$object = new RedSea\input($inputType);
```

## ``public function __construct($inputType);`` public method

### Parameters

#### string ``$inputType``

Defines the type of ``<input>`` tag to generate. The string must match one of the values in the protected ``$inputTypeArray`` property.

### Properties

#### ``use commonHtmlProperties;``

Uses and requires the HTML common properties trait

#### ``protected $tagAttrArray = array();``

The HTML ``input`` tag requires a specific attribute type to define it's functionality. This array contains the following ``input`` tag specific attribute types:

- ``accept``
- ``autocomplete``
- ``autofocus``
- ``checked``
- ``disabled``
- ``dirname``
- ``form``
- ``formaction``
- ``formenct``
- ``formmethod``
- ``formonvalidate``
- ``formtarget``
- ``list``
- ``tab``
- ``maxlength``
- ``min``
- ``minlength``
- ``multiple``
- ``name``
- ``pattern``
- ``placeholder``
- ``readonly``
- ``required``
- ``size``
- ``step``
- ``type``
- ``value``

#### ``protected $inputTypeArray = array();``

The HTML ``input`` tag requires a specific input types to define what sort of input the tag can handle and how the input tag will be rendered by a browser. This array contains the following ``input`` tag specific types:

- ``button``
- ``checkbox``
- ``color``
- ``date``
- ``datetime-local``
- ``email``
- ``file``
- ``hidden``
- ``image``
- ``month``
- ``number``
- ``password``
- ``radio``
- ``range``
- ``reset``
- ``search``
- ``submit``
- ``tel``
- ``text``
- ``time``
- ``url``
- ``week``

## ``

### Parameters

#### datatytype ``parameterName``

Description of the parameter

### Returns

Datatype

Description of response.

### Examples

#### Example Name

```
Code Example
```