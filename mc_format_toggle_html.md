
Filter the HTML for the list/grid/card format switcher in navigation elements.

## Auto-generated Example

```php
add_filter(
   'mc_format_toggle_html',
    function(
        string $toggle,
        string $format,
        string $time
    ) {
        // Your code here.
        return $toggle;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$toggle` HTML output for control.
- *`string`* `$format` Current view format.
- *`string`* `$time` Current time frame.

## Returns

`string` 

## Files

- [my-calendar-navigation.php:1227](https://github.com/joedolson/my-calendar/blob/master/my-calendar-navigation.php#L1227)
```php
apply_filters( 'mc_format_toggle_html', $toggle, $format, $time )
```



[← All Hooks](Hooks)
