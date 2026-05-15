
Append content in the primary column of location fields.

## Auto-generated Example

```php
add_filter(
   'mc_location_container_primary',
    function(
        {string} HTML,
        {object} $data,
        {string} $context
    ) {
        // Your code here.
        return HTML;
    },
    10,
    3
);
```

## Parameters

- *`{string}`* `HTML` content. Default empty string.
- *`{object}`* `$data` Current display object.
- *`{string}`* `$context` Location or event. Tells us the structure of the $data object.

## Returns

`{string}` 

## Files

- [src/my-calendar-locations.php:1047](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-locations.php#L1047)
```php
apply_filters( 'mc_location_container_primary', '', $data, $context )
```



[← All Hooks](Hooks)
