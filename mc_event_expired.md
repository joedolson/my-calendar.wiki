
Execute action once an event is over.

## Auto-generated Example

```php
add_action(
   'mc_event_expired',
    function( object $object ) {
        // Your code here.
    }
);
```

## Parameters

- *`object`* `$object` Event object.

## Files

- [my-calendar-templates.php:1323](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L1323)
```php
do_action( 'mc_event_expired', $event )
```



[← All Hooks](Hooks)
