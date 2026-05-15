
Label to use in place of time for an event with no fixed time.

## Auto-generated Example

```php
add_filter(
   'mc_notime_label',
    function(
        {string} $notime,
        {object} $event
    ) {
        // Your code here.
        return $notime;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$notime` Default value from settings or event post meta.
- *`{object}`* `$event` Event object.

## Returns

`{string}` Text describing when the event occurs. E.g. 'all day' or 'to be determined'.

## Files

- [src/my-calendar-templates.php:994](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L994)
```php
apply_filters( 'mc_notime_label', $notime, $event )
```



[← All Hooks](Hooks)
