
Custom fields after event accessibility selections.

## Auto-generated Example

```php
add_filter(
   'mc_event_access_fields',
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

- *`{string}`* `$output` HTML output.
- *`{bool}`* `$has_data` Has Data.
- *`{object}`* `$data` Event object.

## Returns

`{string}` 

## Files

- [src/my-calendar-event-editor.php:1440](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L1440)
```php
apply_filters( 'mc_event_access_fields', '', $has_data, $data )
```



[← All Hooks](Hooks)
