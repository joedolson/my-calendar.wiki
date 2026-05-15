
Run when multiple locations are deleted.

## Auto-generated Example

```php
add_action(
   'mc_mass_delete_locations',
    function(
        {array} $deleted,
        {array} $failed
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$deleted` Array of location IDs successfully deleted.
- *`{array}`* `$failed` Array of location IDs that were not successfully deleted.

## Files

- [src/my-calendar-location-manager.php:218](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-location-manager.php#L218)
```php
do_action( 'mc_mass_delete_locations', $deleted, $failed )
```



[← All Hooks](Hooks)
