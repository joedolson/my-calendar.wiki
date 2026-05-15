
Render custom fields in the admin.

## Auto-generated Example

```php
add_filter(
   'mc_event_details',
    function(
        {string} $output,
        {bool} $has_data,
        {object} $data,
        {string} $context
    ) {
        // Your code here.
        return $output;
    },
    10,
    4
);
```

## Parameters

- *`{string}`* `$output` HTML output. Default empty string.
- *`{bool}`* `$has_data` If event has data.
- *`{object}`* `$data` Event object.
- *`{string}`* `$context` Admin context.

## Returns

`{string}` 

## Files

- [src/my-calendar-event-editor.php:1844](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L1844)
```php
apply_filters( 'mc_event_details', '', $has_data, $data, 'admin' )
```



[← All Hooks](Hooks)
