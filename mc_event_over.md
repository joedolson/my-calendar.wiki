
Execute action after an event has occurred.

## Auto-generated Example

```php
add_action(
   'mc_event_over',
    function( object $object ) {
        // Your code here.
    }
);
```

## Parameters

- *`object`* `$object` Event object.

## Files

- [includes/date-utilities.php:845](https://github.com/joedolson/my-calendar/blob/master/includes/date-utilities.php#L845)
```php
do_action( 'mc_event_over', $event )
```



[← All Hooks](Hooks)
