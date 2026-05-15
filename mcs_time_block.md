
Filter time block output.

## Auto-generated Example

```php
add_filter(
   'mcs_time_block',
    function(
        {string} $time,
        {object} $event
    ) {
        // Your code here.
        return $time;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$time` HTML time block output.
- *`{object}`* `$event` Event object.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:91](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L91)
```php
apply_filters( 'mcs_time_block', $time, $event )
```



[← All Hooks](Hooks)
