
Filter link to location-specific events in hcard.

## Auto-generated Example

```php
add_filter(
   'mc_location_events_link',
    function(
        {string} $events,
        {object} $post,
        {object} $event
    ) {
        // Your code here.
        return $events;
    },
    10,
    3
);
```

## Parameters

- *`{string}`* `$events` HTML link to location permalink.
- *`{object}`* `$post` Location post object.
- *`{object}`* `$event` Event object being mapped.

## Returns

`{string}` Link.

## Files

- [src/my-calendar-templates.php:498](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L498)
```php
apply_filters( 'mc_location_events_link', $events, $post, $event )
```



[← All Hooks](Hooks)
