
Executed an action when a location is modified.

## Auto-generated Example

```php
add_filter(
   'mc_modify_location',
    function(
        {array} $where,
        {array} $update,
        {array} $post
    ) {
        // Your code here.
        return $where;
    },
    10,
    3
);
```

## Parameters

- *`{array}`* `$where` Array [location_id => $id].
- *`{array}`* `$update` Array of location parameters to update.
- *`{array}`* `$post` POST array.

## Files

- [src/my-calendar-locations.php:437](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-locations.php#L437)
```php
apply_filters( 'mc_modify_location', $where, $update, $_POST )
```



[← All Hooks](Hooks)
