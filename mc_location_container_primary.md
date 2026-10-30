
Append content in the primary column of location fields.

## Auto-generated Example

```php
add_filter(
   'mc_location_container_primary',
    function(
        string $string,
        object $data,
        string $context
    ) {
        // Your code here.
        return $string;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$string` HTML content. Default empty string.
- *`object`* `$data` Current display object.
- *`string`* `$context` Location or event. Tells us the structure of the $data object.

## Returns

`string` 

## Files

- [my-calendar-locations.php:1052](https://github.com/joedolson/my-calendar/blob/master/my-calendar-locations.php#L1052)
```php
apply_filters( 'mc_location_container_primary', '', $data, $context )
```



[← All Hooks](Hooks)
