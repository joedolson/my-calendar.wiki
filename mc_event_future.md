
Execute action before an event will occur.

## Auto-generated Example

```php
add_action(
   'mc_event_future',
    function( object $object ) {
        // Your code here.
    }
);
```

## Parameters

- *`object`* `$object` Event object.

## Files

- [includes/date-utilities.php:837](https://github.com/joedolson/my-calendar/blob/master/includes/date-utilities.php#L837)
```php
do_action( 'mc_event_future', $event )
```



[← All Hooks](Hooks)
