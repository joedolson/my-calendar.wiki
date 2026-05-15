
Filter the display type for event states.

## Auto-generated Example

```php
add_filter(
   'mc_event_states_by_type',
    function(
        {array} $values,
        {string} $type
    ) {
        // Your code here.
        return $values;
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$values` Array of integers representing the event states that match the passed type.
- *`{string}`* `$type` Publication type requested.

## Files

- [src/includes/event-utilities.php:193](https://github.com/joedolson/my-calendar/blob/master/src/includes/event-utilities.php#L193)
```php
apply_filters( 'mc_event_states_by_type', $values, $type )
```



[← All Hooks](Hooks)
