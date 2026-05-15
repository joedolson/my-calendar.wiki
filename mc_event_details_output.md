
Filter event details HTML. Content not including title header.

## Auto-generated Example

```php
add_filter(
   'mc_event_details_output',
    function(
        {string} $details,
        {object} $event
    ) {
        // Your code here.
        return $details;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$details` HTML string. Default empty.
- *`{object}`* `$event` My Calendar event.

## Returns

`{string}` Return empty string to display header only.

## Files

- [src/my-calendar-output.php:252](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L252)
```php
apply_filters( 'mc_event_details_output', $details, $event )
```



[← All Hooks](Hooks)
