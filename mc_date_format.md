
Filter date format in main calendar view.

## Auto-generated Example

```php
add_filter(
   'mc_date_format',
    function(
        string $date_format,
        string $format,
        string $time = null
    ) {
        // Your code here.
        return $date_format;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$date_format` Date format in PHP date format structure.
- *`string`* `$format` Current view format.
- *`string`* `$time` Current view time frame.

## Returns

`string` Date format.

## Files

- [my-calendar-templates.php:1560](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L1560)
```php
apply_filters( 'mc_date_format', mc_date_format(), 'date_span_begin' )
```

- [my-calendar-templates.php:1571](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L1571)
```php
apply_filters( 'mc_date_format', mc_date_format(), 'date_span_end' )
```

- [my-calendar-output.php:2154](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L2154)
```php
apply_filters( 'mc_date_format', $date_format, $params['format'], $params['time'] )
```



[← All Hooks](Hooks)
