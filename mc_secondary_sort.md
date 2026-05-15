
Set secondary sort for getting happening events. Default 'event_title ASC'.

## Auto-generated Example

```php
add_filter(
   'mc_secondary_sort',
    function(
        {string} $secondary_sort,
        {string} $context
    ) {
        // Your code here.
        return $secondary_sort;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$secondary_sort` SQL sort column.
- *`{string}`* `$context` Current function.

## Returns

`{string}` 

## Files

- [src/my-calendar-events.php:244](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-events.php#L244)
```php
apply_filters( 'mc_secondary_sort', 'event_title ASC', 'my_calendar_get_events' )
```

- [src/my-calendar-events.php:876](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-events.php#L876)
```php
apply_filters( 'mc_secondary_sort', 'event_title ASC', 'my_calendar_events_now' )
```



[← All Hooks](Hooks)
