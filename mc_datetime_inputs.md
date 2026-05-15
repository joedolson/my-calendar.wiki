
Filter My Calendar default date/time inputs.

## Auto-generated Example

```php
add_filter(
   'mc_datetime_inputs',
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

- *`{string}`* `$output` HTML output.
- *`{bool}`* `$has_data` If event has data.
- *`{object}`* `$data` Event object.
- *`{string}`* `$context` Admin context.

## Returns

`{string}` 

## Files

- [src/my-calendar-event-editor.php:1756](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L1756)
```php
apply_filters( 'mc_datetime_inputs', '', $has_data, $data, 'admin' )
```



[← All Hooks](Hooks)
