
For large lists of related events, related events are not shown by default. Only runs if number of related events higher than `mc_related_event_limit`.

## Auto-generated Example

```php
add_filter(
   'mc_grouped_events',
    function(
        {string} $output,
        {array} $results
    ) {
        // Your code here.
        return $output;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$output` HTML output of events to shown. Default empty string.
- *`{array}`* `$results` Array of related event objects.

## Returns

`{bool}` 

## Files

- [src/my-calendar-output.php:1582](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L1582)
```php
apply_filters( 'mc_grouped_events', '', $results )
```



[← All Hooks](Hooks)
