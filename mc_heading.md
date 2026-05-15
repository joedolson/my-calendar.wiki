
Filter the main calendar heading in multiday views.

## Auto-generated Example

```php
add_filter(
   'mc_heading',
    function(
        {string} $heading,
        {string} $format,
        {string} $time,
        {string} $template
    ) {
        // Your code here.
        return $heading;
    },
    10,
    4
);
```

## Parameters

- *`{string}`* `$heading` HTML heading for calendar.
- *`{string}`* `$format` Viewed format.
- *`{string}`* `$time` Time frame currently viewed.
- *`{string}`* `$template` Heading template.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:2092](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L2092)
```php
apply_filters( 'mc_heading', date_i18n( $date_format, $current ), $params['format'], $params['time'] )
```

- [src/my-calendar-output.php:2159](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L2159)
```php
apply_filters( 'mc_heading', $heading, $params['format'], $params['time'], $template )
```



[← All Hooks](Hooks)
