
Execute action while an event is happening.

## Auto-generated Example

```php
add_action(
   'mc_event_happening',
    function( object $object ) {
        // Your code here.
    }
);
```

## Parameters

- *`object`* `$object` Event object.

## Files

- [includes/date-utilities.php:783](https://github.com/joedolson/my-calendar/blob/master/includes/date-utilities.php#L783)
```php
do_action( 'mc_event_happening', $event )
```



[← All Hooks](Hooks)
