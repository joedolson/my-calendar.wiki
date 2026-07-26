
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

- [my-calendar-output.php:1778](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L1778)
```php
apply_filters( 'mc_grid_wrapper', 'table', $params['format'] )
```

- [my-calendar-output.php:2177](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L2177)
```php
apply_filters( 'mc_grid_wrapper', 'table', $params['format'] )
```



[← All Hooks](Hooks)
