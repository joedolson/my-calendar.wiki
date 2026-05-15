
Filter container before event details when view details panel is disabled.

## Auto-generated Example

```php
add_filter(
   'mc_before_event_no_details',
    function(
        {string} $container,
        {object} $event,
        {string} $type,
        {string} $time
    ) {
        // Your code here.
        return $container;
    },
    10,
    4
);
```

## Parameters

- *`{string}`* `$container` HTML string.
- *`{object}`* `$event` My Calendar event.
- *`{string}`* `$type` View type.
- *`{string}`* `$time` View timeframe.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:266](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L266)
```php
apply_filters( 'mc_before_event_no_details', '', $event, $type, $time )
```



[← All Hooks](Hooks)
