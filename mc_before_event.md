
Prepend content before single event. Default empty string.

## Auto-generated Example

```php
add_filter(
   'mc_before_event',
    function(
        string $details,
        object $event,
        string $type,
        string $time
    ) {
        // Your code here.
        return $details;
    },
    10,
    4
);
```

## Parameters

- *`string`* `$details` HTML content.
- *`object`* `$event` My Calendar event object.
- *`string`* `$type` View type.
- *`string`* `$time` View timeframe.

## Returns

`string` 

## Files

- [my-calendar-output.php:584](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L584)
```php
apply_filters( 'mc_before_event', $container, $event, $type, $time )
```

- [my-calendar-output.php:1387](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L1387)
```php
apply_filters( 'mc_before_event', '', $event, 'single', $time )
```



[← All Hooks](Hooks)
