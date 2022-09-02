# Include file ``inc/form.inc.php``

The HTML form linked tags can be quite complex, and as such this library contains multiple classes, and one common PHP trait to enable non-inheritance based inclusion of common code into each class.

To simplify the class structure, the classes define the specific properties and attributes of each HTML tag, but the properties and attributes that are common across all these form tags will be defined in a specific static class, that will allow the instanciated tag class to be extended with the standard properties and attributes.

In addition, due to the underlying commonality in how HTML tags work, the individual tag classes only contain the tag-specific logic, but will absorb common logic through the ``commonHTMLProperties`` PHP trait

This library contains the following classes:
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

Generates an HTML ``HTML`` input tag, accepting most if not all of the functionality defined [[on the W3CSchools site]](https://www.w3schools.com/tags/tag_input.asp)

```
$object = new RedSea\input($inputType);
```

### ``input->__construct($inputType);`` public method

#### Parameters

##### string ``$inputType``

Defines the type of ``<input>`` tag to generate. The string must match one of the values in the protected ``$inputTypeArray`` property.

### Properties

#### ``use commonHtmlProperties;``

Uses and requires the HTML common properties trait

#### ``protected $tagAttrArray = array();``

The HTML ``input`` tag requires a specific attribute type to define it's functionality. This array contains the following ``input`` tag specific attribute types, which then define how the tag will be rendered, along with the corresponding types of data it will handle.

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

The HTML ``input`` tag requires a specific input types to define what sort of input the tag can handle and how the input tag will be rendered by a browser. This array contains the following ``input`` tag specific types that define how the tag will display:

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

#### Returns boolean

``true`` on success, ``false`` on error.  In addition, an error will be set in the [[debug class through the debug::err() static method|debug.inc.php]]

### ``input->render()`` public method

Renders the completed HTML code for the ``input`` tag.

#### Parameters

This method takes no parameters.

#### Properties

This method has no properties.

#### Returns string

Returns the string containing the correctly rendered tag.

#### Examples

##### Create a ``button`` type input tag

```
To be determined
```