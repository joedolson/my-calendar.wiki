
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

- [my-calendar-output.php:596](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L596)
```php
apply_filters( 'mc_before_event', $container, $event, $type, $time )
```

- [my-calendar-output.php:1411](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L1411)
```php
apply_filters( 'mc_before_event', '', $event, 'single', $time )
```



[← All Hooks](Hooks)
