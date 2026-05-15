
Execute action when an event's post is deleted.

## Auto-generated Example

```php
add_action(
   'mc_deleted_post',
    function(
        {int} $event_id,
        {int} $post_id
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`{int}`* `$event_id` Event ID.
- *`{int}`* `$post_id` Post ID.

## Files

- [src/my-calendar-event-editor.php:373](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L373)
```php
do_action( 'mc_deleted_post', $event_id, $post_id )
```



[← All Hooks](Hooks)
