
Alter the HTML date header element for the grid view. Default `th`

## Auto-generated Example

```php
add_filter(
   'mc_grid_header_wrapper',
    function(
        {string} $th,
        {string} $format
    ) {
        // Your code here.
        return $th;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$th` HTML element tag without `<>`.
- *`{string}`* `$format` Viewed format.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:1760](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L1760)
```php
apply_filters( 'mc_grid_header_wrapper', 'th', $params['format'] )
```



[← All Hooks](Hooks)
