# Lambada Overloading Syntax
The class [frdl\webfan\App](https://github.com/frdl/webfan/blob/master/lib/frdl/webfan/App.php) supports the following construct by method overloading:
`<?php
/**
* ...
*/


 frdl\webfan\App::God(true, "Demo of the extensible style functionallity 'Lambada crank'", 'frdl\webfan\Autoloading\SourceLoader', false)
/**
* ...
*/
->{'$'}('MyMethodIdentifier', (function($arg){$a = func_get_args(); echo $a[0];}) )
-> {'MyMethodIdentifier'}('Hello world')
->{'$'}('-i!', array( new \webfan\Install(),'run'))
->{'-i!'}() 
/**
* ...
*/`