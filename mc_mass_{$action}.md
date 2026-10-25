
Dynamic action executed when a group of events is bulk modified.

## Auto-generated Example

```php
add_action(
   'mc_mass_*',
    function( array $ids = null ) {
        // Your code here.
    }
);
```

## Parameters

- *`array`* `$ids` Array of event IDs being handled.

## Files

- [my-calendar-event-manager.php:217](https://github.com/joedolson/my-calendar/blob/master/my-calendar-event-manager.php#L217)
```php
do_action( 'mc_mass_' . $action . '_events', $ids )
```



[← All Hooks](Hooks)
