
Execute action after an event has occurred.

## Auto-generated Example

```php
add_action(
   'mc_event_over',
    function( {object} $object ) {
        // Your code here.
    }
);
```

## Parameters

- *`{object}`* `$object` Event object.

## Files

- [src/includes/date-utilities.php:804](https://github.com/joedolson/my-calendar/blob/master/src/includes/date-utilities.php#L804)
```php
do_action( 'mc_event_over', $event )
```



[← All Hooks](Hooks)
