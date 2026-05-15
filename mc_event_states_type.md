
Filter the display conditions of an event status.

Events can either be public; private; or hidden. Public events are visible to all; private events are visible to logged-in users; and hidden events are not visible.

## Auto-generated Example

```php
add_filter(
   'mc_event_states_type',
    function(
        string $return,
        int $states
    ) {
        // Your code here.
        return $return;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$return` Type for the current status.
- *`int`* `$states` An integer representation of a status.

## Files

- [src/includes/event-utilities.php:217](https://github.com/joedolson/my-calendar/blob/master/src/includes/event-utilities.php#L217)
```php
apply_filters( 'mc_event_states_type', $return, $states )
```



[← All Hooks](Hooks)
