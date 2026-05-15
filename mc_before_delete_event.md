
Action run just before an event is deleted.

## Auto-generated Example

```php
add_action(
   'mc_before_delete_event',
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
- *`{int}`* `$post_id` Event Post ID.

## Files

- [src/my-calendar-event-editor.php:875](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L875)
```php
do_action( 'mc_before_delete_event', $event_id, $post_id )
```



[← All Hooks](Hooks)
