
Google maps URL.

## Auto-generated Example

```php
add_filter(
   'mc_map_url',
    function(
        {string} $url,
        {object} $event
    ) {
        // Your code here.
        return $url;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$url` Link to event location on Google Maps.
- *`{object}`* `$event` Event object.

## Returns

`{string}` Link.

## Files

- [src/my-calendar-templates.php:306](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L306)
```php
apply_filters( 'mc_map_url', $map_url, $event )
```



[← All Hooks](Hooks)
