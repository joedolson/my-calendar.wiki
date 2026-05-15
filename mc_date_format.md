
Filter date format in main calendar view.

## Auto-generated Example

```php
add_filter(
   'mc_date_format',
    function(
        {string} $date_format,
        {string} $format,
        {string} $time = null
    ) {
        // Your code here.
        return $date_format;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$date_format` Date format in PHP date format structure.
- *`{string}`* `$format` Current view format.
- *`{string}`* `$time` Current view time frame.

## Returns

`{string}` Date format.

## Files

- [src/my-calendar-templates.php:1536](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L1536)
```php
apply_filters( 'mc_date_format', mc_date_format(), 'date_span_begin' )
```

- [src/my-calendar-templates.php:1547](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L1547)
```php
apply_filters( 'mc_date_format', mc_date_format(), 'date_span_end' )
```

- [src/my-calendar-output.php:2019](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L2019)
```php
apply_filters( 'mc_date_format', $date_format, $params['format'], $params['time'] )
```



[← All Hooks](Hooks)
