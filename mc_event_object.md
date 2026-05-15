
Customize the My Calendar event object.

## Auto-generated Example

```php
add_filter(
   'mc_event_object',
    function( {object} $object ) {
        // Your code here.
        return $object;
    }
);
```

## Parameters

- *`{object}`* `$object` A My Calendar event.

## Returns

`{object}` 

## Files

- [src/my-calendar-events.php:50](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-events.php#L50)
```php
apply_filters( 'mc_event_object', $event )
```



[← All Hooks](Hooks)
