
Filter search events.

## Auto-generated Example

```php
add_filter(
   'mc_searched_events',
    function(
        {array} $event_array,
        {array} $args
    ) {
        // Your code here.
        return $event_array;
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$event_array` Array of found event objects.
- *`{array}`* `$args` Search query arguments.

## Returns

`{array}` 

## Files

- [src/my-calendar-events.php:647](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-events.php#L647)
```php
apply_filters( 'mc_searched_events', $event_array, $args )
```



[← All Hooks](Hooks)
