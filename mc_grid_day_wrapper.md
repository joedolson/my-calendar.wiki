
Alter the date wrapper HTML element for the grid view. Default `td`.

## Auto-generated Example

```php
add_filter(
   'mc_grid_day_wrapper',
    function(
        string $td,
        string $format
    ) {
        // Your code here.
        return $td;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$td` HTML element tag without `<>`.
- *`string`* `$format` Viewed format.

## Returns

`string` 

## Files

- [my-calendar-output.php:2370](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L2370)
```php
apply_filters( 'mc_grid_day_wrapper', 'td', $params['format'] )
```



[← All Hooks](Hooks)
