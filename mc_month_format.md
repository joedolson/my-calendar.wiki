
Filter the date format used for previous link if the previous link is in the same year.

## Auto-generated Example

```php
add_filter(
   'mc_month_format',
    function(
        {string} $format,
        {array} $date,
        {string} $format,
        {string} $time,
        {string} $month
    ) {
        // Your code here.
        return $format;
    },
    10,
    5
);
```

## Parameters

- *`{string}`* `$format` PHP Date format string.
- *`{array}`* `$date` Current date array.
- *`{string}`* `$format` View format.
- *`{string}`* `$time` View time frame.
- *`{string}`* `$month` month used in navigation reference (next month.)

## Returns

`{string}` 

## Files

- [src/my-calendar-navigation.php:609](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-navigation.php#L609)
```php
apply_filters( 'mc_month_format', 'F', $date, $format, $time, $month )
```

- [src/my-calendar-navigation.php:721](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-navigation.php#L721)
```php
apply_filters( 'mc_month_format', 'F', $date, $format, $time, $month )
```



[← All Hooks](Hooks)
