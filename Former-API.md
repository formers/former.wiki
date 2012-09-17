# Former

## Former\Former

This class is the main class - it is your interface for everything in Former. Now of course, Former makes you interact with its subclasses which means you can not only use its methods but the methods of each class used by Former.

### Options

This is a set of options that can be set to modify Former's behavior.

    Former::$useBootstrap = [true|false]
    
Allows you to decide whether you want Former to use Bootstrap's syntax in its output or not. If set to false, you will not have access to any method used by the ControlGroup class.

    Former::$translateFrom = [string] // Defaults to 'validation.attributes'
    
By default Former tries to translate most labels, legends and help texts. For that it first tries to translate the string passed as is, and then it tries to look in a special place that can be defined with this variable - defaulting to 'validation.attributes.mykey'.

    Former::$requiredClass = [string]
    
A class to add to fields that are set as required.