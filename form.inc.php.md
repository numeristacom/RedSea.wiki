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
Prototype
```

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