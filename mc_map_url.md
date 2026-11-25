
Google maps URL.

## Auto-generated Example

```php
add_filter(
   'mc_map_url',
    function(
        string $url,
        object $event
    ) {
        // Your code here.
        return $url;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$url` Link to event location on Google Maps.
- *`object`* `$event` Event object.

## Returns

`string` Link.

## Files

- [my-calendar-templates.php:482](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L482)
```php
apply_filters( 'mc_map_url', $map_url, $event )
```



[← All Hooks](Hooks)
