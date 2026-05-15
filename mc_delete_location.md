
Executed an action when a location is deleted.

## Auto-generated Example

```php
add_action(
   'mc_delete_location',
    function(
        {int|false} $results,
        {int} $location
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`{int|false}`* `$results` Result of database deletion. False if error; number of rows affected if successful.
- *`{int}`* `$location` Location ID.

## Files

- [src/my-calendar-locations.php:462](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-locations.php#L462)
```php
do_action( 'mc_delete_location', $results, $location )
```



[← All Hooks](Hooks)
