
Filter time and date display values.

## Auto-generated Example

```php
add_filter(
   'mc_time_html_values',
    function(
        {array} $times,
        {string} $event->occur_begin,
        {string} $event->occur_end,
        {object} $event
    ) {
        // Your code here.
        return $times;
    },
    10,
    4
);
```

## Parameters

- *`{array}`* `$times` Array with formatted `time_start`, `time_end`, `date_start`, and `date_end`.
- *`{string}`* `$event->occur_begin` Beginning datetime for this event.
- *`{string}`* `$event->occur_end` End datetime for this event.
- *`{object}`* `$event` Event object.

## Returns

`{array}` 

## Files

- [src/my-calendar-output.php:72](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L72)
```php
apply_filters( 'mc_time_html_values', $times, $event->occur_begin, $event->occur_end, $event )
```



[← All Hooks](Hooks)
