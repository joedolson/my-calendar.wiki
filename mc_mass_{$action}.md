
Dynamic action executed when a group of events is bulk modified.

## Auto-generated Example

```php
add_action(
   'mc_mass_*',
    function( {array} $ids = null ) {
        // Your code here.
    }
);
```

## Parameters

- *`{array}`* `$ids` Array of event IDs being handled.

## Files

- [src/my-calendar-event-manager.php:211](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-manager.php#L211)
```php
do_action( 'mc_mass_' . $action . '_events', $ids )
```



[← All Hooks](Hooks)
