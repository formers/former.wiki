# Former

## Former\Former

This class is the main class - it is your interface for everything in Former. Now of course, Former makes you interact with its subclasses which means you can not only use its methods but the methods of each class used by Former.

### Options

This is a set of options that can be set to modify Former's behavior.

```php
Former::$useBootstrap = [true|false]
```

Allows you to decide whether you want Former to use Bootstrap's syntax in its output or not. If set to false, you will not have access to any method used by the ControlGroup class.

```php
Former::$translateFrom = [string] // Defaults to 'validation.attributes'
```

By default Former tries to translate most labels, legends and help texts. For that it first tries to translate the string passed as is, and then it tries to look in a special place that can be defined with this variable - defaulting to 'validation.attributes.mykey'.

```php
Former::$requiredClass = [string]
```

A class to add to fields that are set as required.

### Helpers

```php
Former::populate([array])
```

Populates the fields with an array of values **or** an Eloquent object.

```php
Former::withErrors([Validator/Message])
```

If you have an `$errors` variable from a failed validation, you can feed it to this method and it will automatically set the corresponding fields as incorrect and display the error message right next to them. This is if you're calling `withErrors` in your view. If you're in the controller, you can simply pass the `$validator` object to Former and it will work jsut the same.

```php
Former::withRules([array])
```

Let you pass an array of Laravel rules to Former, to let it try and apply those rules live with HTML attributes such as `pattern`, `maxlength`, etc.

```php
Former::useBootstrap()
```

Alias for `Former::$useBootstrap = true`.

### Form builders

```php
Former::legend([string])
```

Opens a Bootstrap `<legend>` tag in your form – the string passed to Former can be a translation index since Former will attempt to translate it.

```php
Former::open()
```

The `open` method mirrors Laravel's, which means you can refer to the doc for it on Laravel's website. But it also support the magic methods introduced by Bootstrapper for backward compatibility :

```php
Former::horizontal_open()
Former::secure_open()
Former::open_for_files()
Former::secure_vertical_open_for_files()
```

```php
Form::close()
```

Pretty straightforward, simply prints out a `</form>` tag. No argument or nothing.

```php
Form::actions()
```

Here again, this mirrors Bootstrapper's `actions()` function which creates a `<div class='form-actions'>` tag to wrap your submit/reset/back/etc buttons. The only difference is with Bootstrapper to write multiple buttons you'd create an array, with Former you simply use multiple arguments

```php
// Bootstrapper
Form::actions(array( Buttons::submit('Submit'), Buttons::reset('Reset') ))

// Former
Form::actions( Buttons::submit('Submit'), Buttons::reset('Reset') )
```

## Former\Field

This class is what you actually get when you create a field, which means the method listed underneath are only accessible as chained methods after a field was created. To put it simply :

```php
// Here you're using Former
Former::populate($project)

// Here you're actually using the Field class wrapped in Former
Former::text('foo')
```