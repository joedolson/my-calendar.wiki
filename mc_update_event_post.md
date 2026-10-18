
Execute action when an event's post is updated.

## Auto-generated Example

```php
add_action(
   'mc_update_event_post',
    function(
        int $post_id,
        array $post,
        array $data,
        int $event_id,
        string $action
    ) {
        // Your code here.
    },
    10,
    5
);
```

## Parameters

- *`int`* `$post_id` Post ID.
- *`array`* `$post` POST data.
- *`array`* `$data` Submitted event data.
- *`int`* `$event_id` Event ID.
- *`string`* `$action` Action being taken.

## Files

- [my-calendar-event-editor.php:161](https://github.com/joedolson/my-calendar/blob/master/my-calendar-event-editor.php#L161)
```php
do_action( 'mc_update_event_post', $post_id, $post, $data, $event_id, $action )
```

- [my-calendar-event-editor.php:367](https://github.com/joedolson/my-calendar/blob/master/my-calendar-event-editor.php#L367)
```php
do_action( 'mc_update_event_post', $post_id, $post, $data, $event_id, 'add' )
```



[← All Hooks](Hooks)
