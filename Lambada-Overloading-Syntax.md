# Lambada Overloading Syntax Conventions
The class [frdl\webfan\App](https://github.com/frdl/webfan/blob/master/lib/frdl/webfan/App.php) supports the following construct by method overloading:

`<?php`
`//...`

 `frdl\webfan\App::God(true, "Demo of the extensible style functionallity 'Lambada crank'", 'frdl\webfan\Autoloading\SourceLoader', false)`

`//...`

`->{'$'}('MyMethodIdentifier', (function($arg){$a = func_get_args(); echo $a[0];}) )`
`-> {'MyMethodIdentifier'}('Hello world')`
`->{'$'}('-i!', array( new \webfan\Install(),'run'))`
`->{'-i!'}() `
`//...`


## Shortcuts
'$' is a pre-defined **shortcut** , defined in the App constructor by the the method frdl\webfan\App->addShortCut().
The addShortCut method adds a callback to the overloading function mapping of the App class.
It expects two parameters: The method fn and a callable.
Callable could be e.g. a closure or a callable (array or string syntax).
In the above example MyMethodIdentifier "is bound by" a closure while the use of the stupid method identifier -i! will call new \webfan\Install() -> run() .

Amazing, isn't it?
It works, because we can use ->{'any?String'} curly brace to __call overloading methods while using invalid method identifiers. This enables php scripts to work with other or own syntax stylers.

## Method j - Singleton getter
Overloaded callables of frdl\webfan\App will return $this or self::God() to prepare for Lambada syntax style.
The (at this point of development) most important class, the autoloader **frdl\webfan\Autoloading\SourceLoader**  provides the method "j" returning \webfan\App::God().
Each class of this shamework SHOULD provide the method "j". This method MUST return the singletone instance of \webfan\App.


Avoid rough-handling the overloading system, better refer to another classes callable than to extend the App class itself.
Use the class aliasing mapping with care! It is meant to provide a little plugin mechanism:
+ Alias names SHOULD be defined by the core and not implementation code!
+ The plugged real existing class should implement an certain interface or extend a certain abstract or wrapping class. 