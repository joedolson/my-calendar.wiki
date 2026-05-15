
Run when action to clean up duplicate locations is run.

## Auto-generated Example

```php
add_action(
   'mc_clean_duplicate_locations',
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

- [src/my-calendar-location-manager.php:170](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-location-manager.php#L170)
```php
do_action( 'mc_clean_duplicate_locations', $deleted, $failed )
```



[← All Hooks](Hooks)
