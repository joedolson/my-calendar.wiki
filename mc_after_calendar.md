
Append content after the calendar.

## Auto-generated Example

```php
add_filter(
   'mc_after_calendar',
    function(
        string $after,
        array $args
    ) {
        // Your code here.
        return $after;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$after` HTML content.
- *`array`* `$args` Current view arguments.

## Returns

`string` 

## Files

- [my-calendar-output.php:2524](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L2524)
```php
apply_filters( 'mc_after_calendar', '', $args )
```



[← All Hooks](Hooks)
