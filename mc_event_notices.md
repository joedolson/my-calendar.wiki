
Filter notices. This is really handled and used as an action, but is still labeled a filter for backwards compatibility.

## Auto-generated Example

```php
add_filter(
   'mc_event_notices',
    function(
        string $output,
        object $data,
        int $event_id
    ) {
        // Your code here.
        return $output;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$output` Output (unused).
- *`object`* `$data` Event object.
- *`int`* `$event_id` Event ID.

## Returns

`void` 

## Files

- [my-calendar-event-editor.php:1110](https://github.com/joedolson/my-calendar/blob/master/my-calendar-event-editor.php#L1110)
```php
apply_filters( 'mc_event_notices', '', $data, $event_id )
```



[← All Hooks](Hooks)
