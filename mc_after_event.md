
Append content after single event. Default empty string.

## Auto-generated Example

```php
add_filter(
   'mc_after_event',
    function(
        string $details,
        object $event,
        string $type,
        string $time,
        string $process_date
    ) {
        // Your code here.
        return $details;
    },
    10,
    5
);
```

## Parameters

- *`string`* `$details` HTML content. Default empty.
- *`object`* `$event` My Calendar event object.
- *`string`* `$type` View type.
- *`string`* `$time` View timeframe.
- *`string`* `$process_date` Date currently being processed.

## Returns

`string` 

## Files

- [my-calendar-output.php:310](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L310)
```php
apply_filters( 'mc_after_event', '', $event, $type, $time, $process_date )
```

- [my-calendar-output.php:1449](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L1449)
```php
apply_filters( 'mc_after_event', '', $event, 'single', $time, $date )
```



[← All Hooks](Hooks)
