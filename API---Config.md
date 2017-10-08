QL\Config
===============






* Class name: Config
* Namespace: QL

Methods
-------

### getInstance

    QL\Config QL\Config::getInstance()

Get the Config instance



* Visibility: **public**



### use

    QL\Config QL\Config::use($plugins,...$opt)

Global installation plugin



* Visibility: **public**


##### Arguments
* $plugins string|array Plug-in class name, or it can be an array of plug-in class names
* …$opt mixed Multiple parameters that come with the plug-in.

### bind

    QL\Config QL\Config::bind(string $name, Closure $provider)

Global binding custom method



* Visibility: **public**


##### Arguments
- $name string - Invoking the name
- $provide Closure - Called method


