
Filter TimeZone passed to `DateTimeZone` to set event timezone in iCal.

## Auto-generated Example

```php
add_filter(
   'mc_ical_timezone',
    function(
        {string} $tz_id,
        {object} $event
    ) {
        // Your code here.
        return $tz_id;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$tz_id` Existing timezone identifier.
- *`{object}`* `$event` Event object.

## Returns

`{string}` 

## Files

- [src/includes/ical.php:67](https://github.com/joedolson/my-calendar/blob/master/src/includes/ical.php#L67)
```php
apply_filters( 'mc_ical_timezone', $tz_id, $event )
```



[← All Hooks](Hooks)
