
Run action when a group of events are saved.

## Auto-generated Example

```php
add_action(
   'mc_save_grouped_events',
    function(
        {int|false} $result,
        {int} $event_id,
        {array} $update
    ) {
        // Your code here.
    },
    10,
    3
);
```

## Parameters

- *`{int|false}`* `$result` Current action: edit, copy, add.
- *`{int}`* `$event_id` Event ID.
- *`{array}`* `$update` Updated data.

## Files

- [src/my-calendar-group-manager.php:189](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-group-manager.php#L189)
```php
do_action( 'mc_save_grouped_events', $result, $event_id, $update )
```



[← All Hooks](Hooks)
