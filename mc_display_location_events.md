
Filter the arguments used to generate upcoming events for a location. Default ['ltype' => 'name', 'lvalue' => {location_label}, 'type' => 'events', 'after' => 5, 'before' => 0, 'fallback' => 'No events currently scheduled at this location.'].

## Auto-generated Example

```php
add_filter(
   'mc_display_location_events',
    function(
        {array} $args,
        {object} $location
    ) {
        // Your code here.
        return $args;
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$args` Array of upcoming events arguments.
- *`{object}`* `$location` Location object.

## Returns

`{array}` 

## Files

- [src/my-calendar-locations.php:1874](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-locations.php#L1874)
```php
apply_filters( 'mc_display_location_events', $args, $location )
```



[← All Hooks](Hooks)
