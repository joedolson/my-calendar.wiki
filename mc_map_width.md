
Default map width. Default value `100%`.

## Auto-generated Example

```php
add_filter(
   'mc_map_width',
    function(
        {string} $width,
        {object} $event
    ) {
        // Your code here.
        return $width;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$width` Width parameter passed to map container style attribute.
- *`{object}`* `$event` Event or location object containing location information.

## Returns

`{string}` Value.

## Files

- [src/my-calendar-templates.php:1384](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L1384)
```php
apply_filters( 'mc_map_width', '100%', $event )
```



[← All Hooks](Hooks)
