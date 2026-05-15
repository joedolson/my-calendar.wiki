
Source HTML for a single location marker.

## Auto-generated Example

```php
add_filter(
   'mc_map_html',
    function(
        {string} $marker,
        {object} $location
    ) {
        // Your code here.
        return $marker;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$marker` Formatted HTML to be returned.
- *`{object}`* `$location` Event object containing location information.

## Returns

`{string}` Formatted HTML to be parsed by Google Maps JS.

## Files

- [src/my-calendar-templates.php:1445](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L1445)
```php
apply_filters( 'mc_map_html', $marker, $location )
```



[← All Hooks](Hooks)
