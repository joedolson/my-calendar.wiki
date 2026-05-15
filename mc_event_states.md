
Filter available event status types.


state and the value is an array with type and label.

## Auto-generated Example

```php
add_filter(
   'mc_event_states',
    function( {array} Array ) {
        // Your code here.
        return Array;
    }
);
```

## Parameters

- *`{array}`* `Array` of states where key is the integer value of the

## Returns

`{array}` 

## Files

- [src/includes/event-utilities.php:164](https://github.com/joedolson/my-calendar/blob/master/src/includes/event-utilities.php#L164)
```php
apply_filters( 'mc_event_states', $states )
```



[← All Hooks](Hooks)
