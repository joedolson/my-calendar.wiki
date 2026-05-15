
Filter event classes.

## Auto-generated Example

```php
add_filter(
   'mc_event_classes',
    function(
        {array} $classes,
        {object} $event,
        {string} $uid,
        {string} $type
    ) {
        // Your code here.
        return $classes;
    },
    10,
    4
);
```

## Parameters

- *`{array}`* `$classes` Array of classes for event.
- *`{object}`* `$event` Event object.
- *`{string}`* `$uid` Unique ID for this event.
- *`{string}`* `$type` View type.

## Returns

`{array}` 

## Files

- [src/my-calendar-output.php:970](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L970)
```php
apply_filters( 'mc_event_classes', array_unique( $classes ), $event, $uid, $type )
```



[← All Hooks](Hooks)
