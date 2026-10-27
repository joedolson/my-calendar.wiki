
Handle custom fields passed from the importer before doing the import.

## Auto-generated Example

```php
add_action(
   'mc_handle_importer_custom_fields',
    function( string $source ) {
        // Your code here.
    }
);
```

## Parameters

- *`string`* `$source` Importer source name.

## Files

- [my-calendar-migrate.php:40](https://github.com/joedolson/my-calendar/blob/master/my-calendar-migrate.php#L40)
```php
do_action( 'mc_handle_importer_custom_fields', $source )
```



[← All Hooks](Hooks)
