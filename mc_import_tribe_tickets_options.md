
Filter My Tickets profile data before saving.

## Auto-generated Example

```php
add_filter(
   'mc_import_tribe_tickets_options',
    function(
        {array} $registration_options,
        {int} $tribe_id,
        {int} $ticket_id,
        {int} $event_post
    ) {
        // Your code here.
        return $registration_options;
    },
    10,
    4
);
```

## Parameters

- *`{array}`* `$registration_options` Options data to save for new event.
- *`{int}`* `$tribe_id` Tribe event ID.
- *`{int}`* `$ticket_id` Tribe ticket ID.
- *`{int}`* `$event_post` My Calendar event post ID.

## Returns

`{array}` 

## Files

- [src/includes/tribe.php:395](https://github.com/joedolson/my-calendar/blob/master/src/includes/tribe.php#L395)
```php
apply_filters( 'mc_import_tribe_tickets_options', $registration_options, $tribe_id, $ticket_id, $event_post )
```



[← All Hooks](Hooks)
