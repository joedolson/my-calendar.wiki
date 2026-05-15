
Output any custom fields or data required by the importer.

## Auto-generated Example

```php
add_filter(
   'mc_importer_custom_fields',
    function(
        {string} $output,
        {string} $import_source
    ) {
        // Your code here.
        return $output;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$output` HTML output to display. Default empty.
- *`{string}`* `$import_source` Name of source being displayed.

## Returns

`{string}` 

## Files

- [src/my-calendar-migrate.php:90](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-migrate.php#L90)
```php
apply_filters( 'mc_importer_custom_fields', '', $import_source )
```



[← All Hooks](Hooks)
