
Filter the array of events listed in today's events lists.

## Auto-generated Example

```php
add_filter(
   'mc_event_today',
    function(
        {array},
        {array} $events
    ) {
        // Your code here.
        return {array};
    },
    10,
    2
);
```

## Parameters

- `{array}` $todays_events  A multidimensional array of event items with today's date as a key with an array of formatted HTML on event templates on the current date. Other variable names: `$todays_events`
- *`{array}`* `$events` Array of events without private events removed. Values are event objects.

## Returns

`{array}` A multidimensional array of event items with today's date as a key with an array of formatted HTML on event templates on the current date.

## Files

- [src/my-calendar-widgets.php:842](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-widgets.php#L842)
```php
apply_filters( 'mc_event_today', $todays_events, $events )
```



[← All Hooks](Hooks)
