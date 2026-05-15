
Filter the starting day for the [my_calendar] shortcode.

## Auto-generated Example

```php
add_filter(
   'mc_filter_day',
    function(
        {int} $day,
        {array} Shortcode
    ) {
        // Your code here.
        return $day;
    },
    10,
    2
);
```

## Parameters

- *`{int}`* `$day` An integer between 1 and 31.
- *`{array}`* `Shortcode` parameters.

## Returns

`{int}` 

## Files

- [src/my-calendar-output.php:2646](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L2646)
```php
apply_filters( 'mc_filter_day', $shortcode_day, $params )
```



[← All Hooks](Hooks)
