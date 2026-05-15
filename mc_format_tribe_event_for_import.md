
Filter event to be inserted from Tribe.

## Auto-generated Example

```php
add_filter(
   'mc_format_tribe_event_for_import',
    function(
        {array} $my_calendar_event,
        {object} $event,
        {string} $type
    ) {
        // Your code here.
        return $my_calendar_event;
    },
    10,
    3
);
```

## Parameters

- *`{array}`* `$my_calendar_event` Array of data to be passed to mc_check_data.
- *`{object}`* `$event` Post object from tribe_events post type.
- *`{string}`* `$type` Type of data being returned; instance or event.

## Returns

`{array}` 

## Files

- [src/includes/tribe.php:256](https://github.com/joedolson/my-calendar/blob/master/src/includes/tribe.php#L256)
```php
apply_filters( 'mc_format_tribe_event_for_import', $my_calendar_event, $event, $type )
```



[← All Hooks](Hooks)
