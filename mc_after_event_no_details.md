
Filter container after event details when view details panel is disabled.

## Auto-generated Example

```php
add_filter(
   'mc_after_event_no_details',
    function(
        {string} $container,
        {object} $event,
        {string} $type,
        {string} $time,
        {string} $process_date
    ) {
        // Your code here.
        return $container;
    },
    10,
    5
);
```

## Parameters

- *`{string}`* `$container` HTML string. Default empty.
- *`{object}`* `$event` My Calendar event.
- *`{string}`* `$type` View type.
- *`{string}`* `$time` View timeframe.
- *`{string}`* `$process_date` Date currently being processed.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:280](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L280)
```php
apply_filters( 'mc_after_event_no_details', '', $event, $type, $time, $process_date )
```



[← All Hooks](Hooks)
