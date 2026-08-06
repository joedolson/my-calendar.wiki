
Prepend content before the calendar.

## Auto-generated Example

```php
add_filter(
   'mc_before_calendar',
    function(
        string $before,
        array $params
    ) {
        // Your code here.
        return $before;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$before` HTML content.
- *`array`* `$params` Current view arguments.

## Returns

`string` 

## Files

- [my-calendar-output.php:2098](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L2098)
```php
apply_filters( 'mc_before_calendar', '', $params )
```



[← All Hooks](Hooks)
