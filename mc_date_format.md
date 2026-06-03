
End date format used in 'date', 'datespan', and 'multidate' template tags. Default from My Calendar settings.

## Auto-generated Example

```php
add_filter(
   'mc_date_format',
    function(
        string $format,
        string $format,
        string $time = null
    ) {
        // Your code here.
        return $format;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$format` Date Format in PHP date format.
- *`string`* `$format` Current view format.
- *`string`* `$time` Current view time frame.

## Returns

`string` 

## Files

- [my-calendar-output.php:2023](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L2023)
```php
apply_filters( 'mc_date_format', $date_format, $params['format'], $params['time'] )
```

- [my-calendar-templates.php:1537](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L1537)
```php
apply_filters( 'mc_date_format', mc_date_format(), 'date_span_begin' )
```

- [my-calendar-templates.php:1548](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L1548)
```php
apply_filters( 'mc_date_format', mc_date_format(), 'date_span_end' )
```



[← All Hooks](Hooks)
