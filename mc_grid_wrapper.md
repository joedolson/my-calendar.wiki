
Alter the outer wrapper HTML element for the grid view. Default `table`.

## Auto-generated Example

```php
add_filter(
   'mc_grid_wrapper',
    function(
        {string} $table,
        {string} $format
    ) {
        // Your code here.
        return $table;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$table` HTML element tag without `<>`.
- *`{string}`* `$format` Viewed format.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:1775](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L1775)
```php
apply_filters( 'mc_grid_wrapper', 'table', $params['format'] )
```

- [src/my-calendar-output.php:2173](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L2173)
```php
apply_filters( 'mc_grid_wrapper', 'table', $params['format'] )
```



[← All Hooks](Hooks)
