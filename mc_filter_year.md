
Filter the starting year for the [my_calendar] shortcode.

## Auto-generated Example

```php
add_filter(
   'mc_filter_year',
    function(
        int $year,
        array $params
    ) {
        // Your code here.
        return $year;
    },
    10,
    2
);
```

## Parameters

- *`int`* `$year` An integer between 0 and 3000.
- *`array`* `$params` Shortcode parameters.

## Returns

`int` 

## Files

- [my-calendar-output.php:2758](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L2758)
```php
apply_filters( 'mc_filter_year', $shortcode_year, $params )
```



[← All Hooks](Hooks)
