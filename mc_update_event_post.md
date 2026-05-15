
Execute action when an event's post is updated.

## Auto-generated Example

```php
add_action(
   'mc_update_event_post',
    function(
        {int} $post_id,
        {array} $post,
        {array} $data,
        {int} $event_id,
        {string} $action
    ) {
        // Your code here.
    },
    10,
    5
);
```

## Parameters

- *`{int}`* `$post_id` Post ID.
- *`{array}`* `$post` POST data.
- *`{array}`* `$data` Submitted event data.
- *`{int}`* `$event_id` Event ID.
- *`{string}`* `$action` Action being taken.

## Files

- [src/my-calendar-event-editor.php:134](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L134)
```php
do_action( 'mc_update_event_post', $post_id, $post, $data, $event_id, $action )
```

- [src/my-calendar-event-editor.php:330](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L330)
```php
do_action( 'mc_update_event_post', $post_id, $post, $data, $event_id, 'add' )
```



[← All Hooks](Hooks)
