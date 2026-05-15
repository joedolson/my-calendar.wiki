
Filter calendar update data before saving an individual event when managing groups.

## Auto-generated Example

```php
add_filter(
   'mc_update_group_data',
    function(
        {array} $update,
        {string} $event_author,
        {string} $action,
        {int} $event_id
    ) {
        // Your code here.
        return $update;
    },
    10,
    4
);
```

## Parameters

- *`{array}`* `$update` Event update data for groups.
- *`{string}`* `$event_author` Author for these events.
- *`{string}`* `$action` Action performed.
- *`{int}`* `$event_id` Event ID being updated.

## Returns

`{array}` 

## Files

- [src/my-calendar-group-manager.php:169](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-group-manager.php#L169)
```php
apply_filters( 'mc_update_group_data', $update, $event_author, $action, $event_id )
```



[← All Hooks](Hooks)
