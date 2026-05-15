
Source HTML for generating a map of calendar locations.

## Auto-generated Example

```php
add_filter(
   'mc_gmap_html',
    function(
        {string} $output,
        {object|array} $event
    ) {
        // Your code here.
        return $output;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$output` Formatted HTML to be returned.
- *`{object|array}`* `$event` Object or array of objects containing one or more objects with location information.

## Returns

`{string}` Formatted HTML to be parsed by Google Maps JS.

## Files

- [src/my-calendar-templates.php:1463](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L1463)
```php
apply_filters( 'mc_gmap_html', $markers, $event )
```



[← All Hooks](Hooks)
