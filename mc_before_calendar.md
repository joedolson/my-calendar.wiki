
Prepend content before the calendar.

## Auto-generated Example

```php
add_filter(
   'mc_before_calendar',
    function(
        {string} $before,
        {array} $params
    ) {
        // Your code here.
        return $before;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$before` HTML content.
- *`{array}`* `$params` Current view arguments.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:1963](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L1963)
```php
apply_filters( 'mc_before_calendar', '', $params )
```



[← All Hooks](Hooks)
