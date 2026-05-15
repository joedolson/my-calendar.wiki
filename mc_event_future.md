
Execute action before an event will occur.

## Auto-generated Example

```php
add_action(
   'mc_event_future',
    function( {object} $object ) {
        // Your code here.
    }
);
```

## Parameters

- *`{object}`* `$object` Event object.

## Files

- [src/includes/date-utilities.php:794](https://github.com/joedolson/my-calendar/blob/master/src/includes/date-utilities.php#L794)
```php
do_action( 'mc_event_future', $event )
```



[← All Hooks](Hooks)
