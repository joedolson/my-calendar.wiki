
Change the element wrapping a week of events in grid view. Default `tr`.

## Auto-generated Example

```php
add_filter(
   'mc_grid_week_wrapper',
    function(
        string $format,
        string $format
    ) {
        // Your code here.
        return $format;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$format` Date format per PHP date formatting.
- *`string`* `$format` Current view format.

## Returns

`string` 

## Files

- [my-calendar-output.php:2262](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L2262)
```php
apply_filters( 'mc_grid_week_wrapper', 'tr', $params['format'] )
```



[← All Hooks](Hooks)
