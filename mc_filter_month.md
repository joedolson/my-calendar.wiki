
Filter the starting month for the [my_calendar] shortcode.

## Auto-generated Example

```php
add_filter(
   'mc_filter_month',
    function(
        int $month,
        array $params
    ) {
        // Your code here.
        return $month;
    },
    10,
    2
);
```

## Parameters

- *`int`* `$month` An integer between 1 and 12.
- *`array`* `$params` Shortcode parameters.

## Returns

`int` 

## Files

- [my-calendar-output.php:2791](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L2791)
```php
apply_filters( 'mc_filter_month', $shortcode_month, $params )
```



[← All Hooks](Hooks)
