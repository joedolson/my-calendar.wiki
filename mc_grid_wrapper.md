
Alter the outer wrapper HTML element for the grid view. Default `table`.

## Auto-generated Example

```php
add_filter(
   'mc_grid_wrapper',
    function(
        string $table,
        string $format
    ) {
        // Your code here.
        return $table;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$table` HTML element tag without `<>`.
- *`string`* `$format` Viewed format.

## Returns

`string` 

## Files

- [my-calendar-output.php:1768](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L1768)
```php
apply_filters( 'mc_grid_wrapper', 'table', $params['format'] )
```

- [my-calendar-output.php:2259](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L2259)
```php
apply_filters( 'mc_grid_wrapper', 'table', $params['format'] )
```



[← All Hooks](Hooks)
