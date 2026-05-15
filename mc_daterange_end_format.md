
End date format used in 'enddate' and 'daterange' template tags. Default from My Calendar settings.

## Auto-generated Example

```php
add_filter(
   'mc_daterange_end_format',
    function(
        {string} $format,
        string {string}
    ) {
        // Your code here.
        return $format;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$format` Date Format in PHP date format.
- *`string`* `{string}` $context 'template_end'. Other variable names: `$template_end`

## Returns

`{string}` Date format.

## Files

- [src/my-calendar-templates.php:674](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L674)
```php
apply_filters( 'mc_daterange_end_format', $date_format, 'template_end' )
```



[← All Hooks](Hooks)
