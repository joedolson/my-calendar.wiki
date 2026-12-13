
Action run just before an event is deleted.

## Auto-generated Example

```php
add_action(
   'mc_before_delete_event',
    function(
        int $event_id,
        int $post_id
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`int`* `$event_id` Event ID.
- *`int`* `$post_id` Event Post ID.

## Files

- [my-calendar-event-editor.php:1008](https://github.com/joedolson/my-calendar/blob/master/my-calendar-event-editor.php#L1008)
```php
do_action( 'mc_before_delete_event', $event_id, $post_id )
```



[← All Hooks](Hooks)
