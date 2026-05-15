
Filter iCal download 'from' date.

## Auto-generated Example

```php
add_filter(
   'mc_ical_download_from',
    function(
        {string} $from,
        {string} $p
    ) {
        // Your code here.
        return $from;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$from` Date string.
- *`{string}`* `$p` Date span.

## Returns

`{string}` 

## Files

- [src/my-calendar-api.php:316](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-api.php#L316)
```php
apply_filters( 'mc_ical_download_from', $from, $p )
```



[← All Hooks](Hooks)
