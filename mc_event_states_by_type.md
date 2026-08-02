
Filter the display type for event states.

## Auto-generated Example

```php
add_filter(
   'mc_event_states_by_type',
    function(
        array $values,
        string $type
    ) {
        // Your code here.
        return $values;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$values` Array of integers representing the event states that match the passed type.
- *`string`* `$type` Publication type requested.

## Files

- [includes/event-utilities.php:195](https://github.com/joedolson/my-calendar/blob/master/includes/event-utilities.php#L195)
```php
apply_filters( 'mc_event_states_by_type', $values, $type )
```



[← All Hooks](Hooks)
