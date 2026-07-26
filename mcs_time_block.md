
Filter time block output.

## Auto-generated Example

```php
add_filter(
   'mcs_time_block',
    function(
        string $time,
        object $event
    ) {
        // Your code here.
        return $time;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$time` HTML time block output.
- *`object`* `$event` Event object.

## Returns

`string` 

## Files

- [my-calendar-output.php:94](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L94)
```php
apply_filters( 'mcs_time_block', $time, $event )
```



[← All Hooks](Hooks)
