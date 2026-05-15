
Action run when a single date of an event is deleted.

## Auto-generated Example

```php
add_action(
   'mc_delete_event_instance',
    function(
        {int} $event_id,
        {int} $post_id,
        {int} $event_in
    ) {
        // Your code here.
    },
    10,
    3
);
```

## Parameters

- *`{int}`* `$event_id` Event ID.
- *`{int}`* `$post_id` Post ID.
- *`{int}`* `$event_in` Event instance ID.

## Files

- [src/my-calendar-event-editor.php:900](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L900)
```php
do_action( 'mc_delete_event_instance', $event_id, $post_id, $event_in )
```



[← All Hooks](Hooks)
