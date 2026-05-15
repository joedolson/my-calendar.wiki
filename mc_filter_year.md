
Filter the starting year for the [my_calendar] shortcode.

## Auto-generated Example

```php
add_filter(
   'mc_filter_year',
    function(
        {int} $year,
        {array} Shortcode
    ) {
        // Your code here.
        return $year;
    },
    10,
    2
);
```

## Parameters

- *`{int}`* `$year` An integer between 0 and 3000.
- *`{array}`* `Shortcode` parameters.

## Returns

`{int}` 

## Files

- [src/my-calendar-output.php:2624](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L2624)
```php
apply_filters( 'mc_filter_year', $shortcode_year, $params )
```



[← All Hooks](Hooks)
