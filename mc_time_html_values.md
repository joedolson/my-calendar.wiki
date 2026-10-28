
Filter time and date display values.

## Auto-generated Example

```php
add_filter(
   'mc_time_html_values',
    function(
        array $times,
        string $event_occur_begin,
        string $event_occur_end,
        object $event
    ) {
        // Your code here.
        return $times;
    },
    10,
    4
);
```

## Parameters

- *`array`* `$times` Array with formatted `time_start`, `time_end`, `date_start`, and `date_end`.
- *`string`* `$event_occur_begin` Beginning datetime for this event.
- *`string`* `$event_occur_end` End datetime for this event.
- *`object`* `$event` Event object.

## Returns

`array` 

## Files

- [my-calendar-output.php:74](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L74)
```php
apply_filters( 'mc_time_html_values', $times, $event->occur_begin, $event->occur_end, $event )
```



[← All Hooks](Hooks)
