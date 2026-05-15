
Set primary sort for getting happening events. Default 'occur_begin'.

## Auto-generated Example

```php
add_filter(
   'mc_primary_sort',
    function(
        {string} $primary_sort,
        {string} $context
    ) {
        // Your code here.
        return $primary_sort;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$primary_sort` SQL sort column.
- *`{string}`* `$context` Current function.

## Returns

`{string}` 

## Files

- [src/my-calendar-events.php:233](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-events.php#L233)
```php
apply_filters( 'mc_primary_sort', 'occur_begin', 'my_calendar_get_events' )
```

- [src/my-calendar-events.php:865](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-events.php#L865)
```php
apply_filters( 'mc_primary_sort', 'occur_begin', 'my_calendar_events_now' )
```



[← All Hooks](Hooks)
