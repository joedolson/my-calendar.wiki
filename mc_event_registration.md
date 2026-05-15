
Filter event registration fields.

## Auto-generated Example

```php
add_filter(
   'mc_event_registration',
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

- *`{string}`* `$output` HTML output. Default empty.
- *`{bool}`* `$has_data` Whether this event has data.
- *`{object}`* `$data` Event data object.
- *`{string}`* `$context` Indicates this is running in the admin.

## Returns

`{string}` 

## Files

- [src/my-calendar-group-manager.php:572](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-group-manager.php#L572)
```php
apply_filters( 'mc_event_registration', '', $has_data, $data, 'admin' )
```

- [src/my-calendar-event-editor.php:1459](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L1459)
```php
apply_filters( 'mc_event_registration', '', $has_data, $data, 'admin' )
```



[← All Hooks](Hooks)
