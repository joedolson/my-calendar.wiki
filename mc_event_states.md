
Filter available event status types.


state and the value is an array with type and label.

## Auto-generated Example

```php
add_filter(
   'mc_event_states',
    function( array $states ) {
        // Your code here.
        return $states;
    }
);
```

## Parameters

- *`array`* `$states` Array of states where key is the integer value of the

## Files

- [includes/event-utilities.php:166](https://github.com/joedolson/my-calendar/blob/master/includes/event-utilities.php#L166)
```php
apply_filters( 'mc_event_states', $states )
```



[← All Hooks](Hooks)
