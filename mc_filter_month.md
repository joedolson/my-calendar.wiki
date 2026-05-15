
Filter the starting month for the [my_calendar] shortcode.

## Auto-generated Example

```php
add_filter(
   'mc_filter_month',
    function(
        {int} $month,
        {array} Shortcode
    ) {
        // Your code here.
        return $month;
    },
    10,
    2
);
```

## Parameters

- *`{int}`* `$month` An integer between 1 and 12.
- *`{array}`* `Shortcode` parameters.

## Returns

`{int}` 

## Files

- [src/my-calendar-output.php:2635](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L2635)
```php
apply_filters( 'mc_filter_month', $shortcode_month, $params )
```



[← All Hooks](Hooks)
