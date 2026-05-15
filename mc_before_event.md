
Prepend content before single event. Default empty string.

## Auto-generated Example

```php
add_filter(
   'mc_before_event',
    function(
        {string} $details,
        {object} $event,
        {string} $type,
        {string} $time
    ) {
        // Your code here.
        return $details;
    },
    10,
    4
);
```

## Parameters

- *`{string}`* `$details` HTML content.
- *`{object}`* `$event` My Calendar event object.
- *`{string}`* `$type` View type.
- *`{string}`* `$time` View timeframe.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:589](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L589)
```php
apply_filters( 'mc_before_event', $container, $event, $type, $time )
```

- [src/my-calendar-output.php:1414](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L1414)
```php
apply_filters( 'mc_before_event', '', $event, 'single', $time )
```



[← All Hooks](Hooks)
