
Perform an action after an event has been imported from Tribe Events Calendar to My Calendar.

## Auto-generated Example

```php
add_action(
   'my_calendar_event_imported_from_tribe',
    function(
        {int} $tribe_id,
        {int} $event_id,
        {int} $event_post
    ) {
        // Your code here.
    },
    10,
    3
);
```

## Parameters

- *`{int}`* `$tribe_id` Post ID from Tribe Events.
- *`{int}`* `$event_id` Event ID from My Calendar.
- *`{int}`* `$event_post` Post ID for My Calendar event.

## Files

- [src/includes/tribe.php:141](https://github.com/joedolson/my-calendar/blob/master/src/includes/tribe.php#L141)
```php
do_action( 'my_calendar_event_imported_from_tribe', $tribe_id, $event_id, $response['event_post'] )
```



[← All Hooks](Hooks)
