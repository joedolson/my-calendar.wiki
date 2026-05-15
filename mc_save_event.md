
Run action when an event is saved.

## Auto-generated Example

```php
add_action(
   'mc_save_event',
    function(
        {string} $action,
        {array} $data,
        {int} $event_id,
        {int|false} $result
    ) {
        // Your code here.
    },
    10,
    4
);
```

## Parameters

- *`{string}`* `$action` Current action: edit, copy, add.
- *`{array}`* `$data` Data updated.
- *`{int}`* `$event_id` Event ID.
- *`{int|false}`* `$result` Result of the DB update query.

## Files

- [src/my-calendar-event-editor.php:556](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L556)
```php
do_action( 'mc_save_event', $action, $data, $event_id, $result )
```



[← All Hooks](Hooks)
