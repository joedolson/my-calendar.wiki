
Alter the date format used to show the current day in grid view. Default 'j'.

## Auto-generated Example

```php
add_filter(
   'mc_grid_date',
    function(
        {string} $format,
        {array} $params
    ) {
        // Your code here.
        return $format;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$format` Date format per PHP date formatting.
- *`{array}`* `$params` Array of view arguments.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:2227](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L2227)
```php
apply_filters( 'mc_grid_date', 'j', $params )
```



[← All Hooks](Hooks)
