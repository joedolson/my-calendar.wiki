
Container for custom fields inserted after the event title field.

## Auto-generated Example

```php
add_filter(
   'mc_insert_custom_fields',
    function(
        {string} $output,
        {bool} $has_data,
        {object} $data
    ) {
        // Your code here.
        return $output;
    },
    10,
    3
);
```

## Parameters

- *`{string}`* `$output` Output HTML.
- *`{bool}`* `$has_data` Has data.
- *`{object}`* `$data` Event object.

## Returns

`{string}` 

## Files

- [src/my-calendar-event-editor.php:1702](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L1702)
```php
apply_filters( 'mc_insert_custom_fields', '', $has_data, $data )
```



[← All Hooks](Hooks)
