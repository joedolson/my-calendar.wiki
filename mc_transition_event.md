
Execute an action when an event changes status.

## Auto-generated Example

```php
add_action(
   'mc_transition_event',
    function(
        int $prev_event_status,
        int $new_event_status,
        string $action,
        array $update,
        int $event_id
    ) {
        // Your code here.
    },
    10,
    5
);
```

## Parameters

- *`int`* `$prev_event_status` Previous status.
- *`int`* `$new_event_status` New status.
- *`string`* `$action` Action being performed.
- *`array`* `$update` Submitted event data.
- *`int`* `$event_id` Event ID.

## Files

- [includes/post-types.php:666](https://github.com/joedolson/my-calendar/blob/master/includes/post-types.php#L666)
```php
do_action( 'mc_transition_event', $previous_status, 1, 'edit', array(), $event_id )
```

- [my-calendar-event-editor.php:906](https://github.com/joedolson/my-calendar/blob/master/my-calendar-event-editor.php#L906)
```php
do_action( 'mc_transition_event', (int) $post['prev_event_status'], $new_event_status, $action, $update, $event_id )
```



[← All Hooks](Hooks)
