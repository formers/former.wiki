Former is used as a View helper – it provides a class that you can use directly in your views to output HTML code.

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

Former uses a fluent interface for building up form objects. Former objects don't actually function until they are cast to a string or `->render()`'d.