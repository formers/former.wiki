# Getting started

## Core concept

Former is to be used as a View helper – meaning it provides for you a class that you can use directly in your views to output HTML code.

```php
<?= Former::open()->method('GET') ?>
	<?= Former::text('name')->required() ?>
<?= Former::close() ?>
```

If you're using Twig or other more closed view templating systems, you can still use Former's classes outside :

```php
$form = (string)Former::open()->method('GET');
	$form .= Former::text('name')->required();
$form .= Former::close();
```

## Installation
Require Former package using Composer:

    composer require anahkiasen/former:4.0.*@dev   # For Laravel 4, use composer require anahkiasen/former:~3.5

Then run "composer update". Next modify your `app/config/app.php`. In the `providers` array add :

    Former\FormerServiceProvider::class

Add then alias Former's main class by adding its facade to the `aliases` array in the same file :

    'Former' => 'Former\Facades\Former',

### With Package installer

Simply do `php artisan config:publish anahkiasen/former`

### Outside of a framework

Add Former to your Composer file. Then do this :

```php
use Former\Facades\Former;
```

And you're done.