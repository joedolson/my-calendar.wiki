
Insert content before the event form. Not in the form.

## Auto-generated Example

```php
add_filter(
   'mc_before_event_form',
    function(
        string $output,
        int $event_id
    ) {
        // Your code here.
        return $output;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$output` HTML output. Default empty string.
- *`int`* `$event_id` Event ID.

## Returns

`string` 

## Files

- [my-calendar-event-editor.php:1713](https://github.com/joedolson/my-calendar/blob/master/my-calendar-event-editor.php#L1713)
```php
apply_filters( 'mc_before_event_form', '', $event_id )
```



[← All Hooks](Hooks)
