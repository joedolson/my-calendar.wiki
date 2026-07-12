
Set primary sort for getting happening events. Default 'occur_begin'.

## Auto-generated Example

```php
add_filter(
   'mc_primary_sort',
    function(
        string $primary_sort,
        string $context
    ) {
        // Your code here.
        return $primary_sort;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$primary_sort` SQL sort column.
- *`string`* `$context` Current function.

## Returns

`string` 

## Files

- [my-calendar-events.php:233](https://github.com/joedolson/my-calendar/blob/master/my-calendar-events.php#L233)
```php
apply_filters( 'mc_primary_sort', 'occur_begin', 'my_calendar_get_events' )
```

- [my-calendar-events.php:870](https://github.com/joedolson/my-calendar/blob/master/my-calendar-events.php#L870)
```php
apply_filters( 'mc_primary_sort', 'occur_begin', 'my_calendar_events_now' )
```



[← All Hooks](Hooks)
