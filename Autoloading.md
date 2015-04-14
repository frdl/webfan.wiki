# Autoloading
The [frdl\webfan\Autoloading\SourceLoader](https://github.com/frdl/webfan/blob/master/.ApplicationComposer/lib/frdl/webfan/Autoloading/SourceLoader.php) autoloader class provides to use the following autoloader strategies or a mix of them within one application:
+ psr-0
+ psr-4
+ class mapping
+ Remote (RPC)


[Example file](https://github.com/frdl/webfan/blob/master/tests/boots.endpoint.test.cli.php)

## Methods


**Note: ** The remote RPC autoloading is a [stream wrapper registered by the App class](https://github.com/frdl/webfan/wiki/Streams-Map), wich is a stream wrapper itself in this case and wich delegates the streaming methods to the plugged aliased classes, webfan\Loader in the case of autoloading source.


### Disable Remote Autoloader
`
    <?php

    //...
    /**
    *
    * Disable remote autoloading:
    *
    **/

    webfan\Loader::top()
              ->  unregister(array(webfan\Loader::top(),'autoloadClassFromServer'))
       ;

     //...
    ?>`

