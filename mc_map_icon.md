
URL to Google Map marker image.

## Auto-generated Example

```php
add_filter(
   'mc_map_icon',
    function(
        {string} $icon,
        {object} $location,
        string {string}
    ) {
        // Your code here.
        return $icon;
    },
    10,
    3
);
```

## Parameters

- *`{string}`* `$icon` Formatted HTML to be returned.
- *`{object}`* `$location` Event or location object containing location information.
- *`string`* `{string}` $source 'location'. Event source removed in 3.5. Other variable names: `$location`

## Returns

`{string}` URL to icon.

## Files

- [src/my-calendar-templates.php:1416](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L1416)
```php
apply_filters( 'mc_map_icon', '//maps.google.com/mapfiles/marker_green.png', $location, 'location' )
```



[← All Hooks](Hooks)
