# File ``inc/template.inc.php``

The template class is the master object that contains HTML for output.  

You can load a template HTML file, and you will can set variables or replace div elements by their HTML DOM ID from external HTML library files.

A library file is another HTML file that you will pick up to extract and customise content to be merged  with the template loaded into the constructor.

You can add variable placeholders to the template, defined by you in enclosed in double square brackets, for example ``*MyVar*``, and replace these variables with data via class methods. When you render the output, all these values will be compiled and the HTML template will rendered with all values you set.

Note that div ID's must be unique otherwise the lookup will generate errors.

If you include variable placeholders with the same in the template or in any external ressources, when the output is rendered, they will all be replaced with the last value set for that variable placeholder.

This file contains one class, ``template``.

## Class ``template``

### Definition

- Namespace: RedSea
- File: ``inc/debug.inc.php``


```
$object = new RedSea\template($templatePath, optional $variableDelimiter='*');
```

### Properties

#### Internally used ``private $variableArray = array()``

Private property that will be used to contain all variable values that are used by the ``get()`` and ``set()`` methods, along with the final ``render()``.

#### Internally used ``private $variableArray = array()``

Private property that will be used to contain all variable values that are used by the ``get()`` and ``set()`` methods, along with the final ``render()``.

#### Internally used ``private $templateContent = null``

Private property that stores the HTML template content, as set through the class constructor.

#### Internally used ``private $templateVariableDelimiter = null``

Private property that stores the RedSea variable delimiter string. By default, this string can be any repeating character. By default, the constructor will set this to ``*``, so that HTML templates using variable placeholders must be delimited with an opening and closing ``*``, but you can set a different character or symbol through the constructor.

---

## ``template->__constructor`` method

### Definition

- Namespace: RedSea
- File: ``inc/debug.inc.php``

Class constructor, called during class instantiation

```
$tmpl = new RedSea\template($pathToTemplateFile, optional $placeholderDelimiter);
```

### Parameters

#### string ``$pathToTemplateFile``

A string containing the full path to the HTML template that you want to load into the template class.

#### optional string ``$placeholderDelimiter``

A string that you can set to use a different placeholder delimiter characters. By default this is ``*``.

### Returns

Boolean

- ``true`` if the template was loaded correctly. 
- ``false`` on error. In addition, an error will be set in the [[debug class through the ``debug::err()`` static method|debug.inc.php]]

---

## ``template->set()`` method

### Definition

- Namespace: RedSea
- File: ``inc/debug.inc.php``

Sets or appends a variable to be added to the template upon ``template->render()``.

```
$template->set($variableName, optional $variableValue=null, optional $appendValue=false);
```

### Parameters

#### string ``$variableName``

Unique identifying name of the variable / placeholder tag to set or update. Each set placeholder must correspond to a placeholder loaded in the template, so that they can be replaced by the corresponding variable value.

#### optional string ``$variableValue``

The value to be set for the given ``$variableName``. By default, the value will be null, ensuring that even if no actual value is set, the placeholder will be substituted in the template so the raw placeholder will not be displayed in the final render.

#### optional string ``$appendValue``

If ``true`` then the ``$variableValue`` will be appended to the ``$variableName``. If ``false``, any existing value will be overwritten. Default ``false``.


### Returns

``Void``

### Examples

#### Set or overwrite a placeholder value

```
$templ->set('name', $firstName);
```

#### Append a value to an existing placeholder

```
$templ->set('name', ' ' . $lastName, true);
```

---

## ``template->get()`` method

### Definition

- Namespace: RedSea
- File: ``inc/debug.inc.php``

Returns a value previously saved by the ``set()`` method.

```
$returnValue = $template->get('placeholderName');
```

### Parameters

#### string ``$placeholderName``

Unique name of the placeholder to return.

### Returns

String / boolean

Returns the string stored in the corresponding placeholder. If the specified placeholder does not exist, it will return ``false``and an error will be set in the [[debug class through the ``debug::err()`` static method|debug.inc.php]]

### Examples

#### Getting a placeholder

```
$p = $tmpl->get('name');
```

#### Checking for an error

```
$p = $tmpl->get('NotHere');
if($p == false && debug::$errorFlag) {
   echo debug::getLastError();
} else {
   echo $p;
}
```

---

## methodName(parameters) method/class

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

---

## methodName(parameters) method/class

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

---

## methodName(parameters) method/class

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

---