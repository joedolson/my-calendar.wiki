
Filter permissions to edit an event via the My Calendar Pro REST API.

## Auto-generated Example

```php
add_filter(
   'mc_api_can_edit_event',
    function(
        {bool} $return,
        {object|int} $event
    ) {
        // Your code here.
        return $return;
    },
    10,
    2
);
```

## Parameters

- *`{bool}`* `$return` True if API user can edit this event.
- *`{object|int}`* `$event` The ID of the current event or an event object.

## Returns

`{bool}` 

## Files

- [src/my-calendar-event-manager.php:1179](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-manager.php#L1179)
```php
apply_filters( 'mc_api_can_edit_event', false, $event )
```



[← All Hooks](Hooks)
