
Filter the label for an event state.

## Auto-generated Example

```php
add_filter(
   'mc_event_states_label',
    function(
        {string} $return,
        {int} $states
    ) {
        // Your code here.
        return $return;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$return` Type for the current status.
- *`{int}`* `$states` An integer representation of a status.

## Returns

`{string}` 

## Files

- [src/includes/event-utilities.php:241](https://github.com/joedolson/my-calendar/blob/master/src/includes/event-utilities.php#L241)
```php
apply_filters( 'mc_event_states_label', $return, $states )
```



[← All Hooks](Hooks)
