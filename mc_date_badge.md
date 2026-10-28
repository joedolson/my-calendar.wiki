
Filter the date badge HTML.

## Auto-generated Example

```php
add_filter(
   'mc_date_badge',
    function(
        string $badge,
        int $time,
        string $date
    ) {
        // Your code here.
        return $badge;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$badge` HTML output of the badge.
- *`int`* `$time` Timestamp used.
- *`string`* `$date` Date string passed into function.

## Returns

`string` 

## Files

- [my-calendar-templates.php:1213](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L1213)
```php
apply_filters( 'mc_date_badge', $badge, $time, $date )
```



[← All Hooks](Hooks)
