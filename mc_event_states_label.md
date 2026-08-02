
Filter the label for an event state.

## Auto-generated Example

```php
add_filter(
   'mc_event_states_label',
    function(
        string $return,
        int $state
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
- *`int`* `$state` An integer representation of a status.

## Returns

`string` 

## Files

- [includes/event-utilities.php:246](https://github.com/joedolson/my-calendar/blob/master/includes/event-utilities.php#L246)
```php
apply_filters( 'mc_event_states_label', $return, $state )
```



[← All Hooks](Hooks)
