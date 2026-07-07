
End date format used in 'date_end_utc'. Default from My Calendar settings.

## Auto-generated Example

```php
add_filter(
   'mc_date_utc_format',
    function(
        string $format,
        string string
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
- *`string`* `string` $context 'template_end_ts'. Other variable names: `string $context 'template_begin_ts'.`, `$template_begin_ts`, `$template_end_ts`

## Returns

`string` Date format.

## Files

- [my-calendar-templates.php:641](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L641)
```php
apply_filters( 'mc_date_utc_format', $date_format, 'template_begin_ts' )
```

- [my-calendar-templates.php:652](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L652)
```php
apply_filters( 'mc_date_utc_format', $date_format, 'template_end_ts' )
```



[← All Hooks](Hooks)
