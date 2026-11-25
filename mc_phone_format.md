
Format a phone number for display in template tags.

## Auto-generated Example

```php
add_filter(
   'mc_phone_format',
    function(
        string $number,
        string string
    ) {
        // Your code here.
        return $number;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$number` Phone number as saved in `$location->location_phone`.
- *`string`* `string` $context 'phone2'. Other variable names: `string $context 'phone'.`, `$phone`, `$phone2`

## Returns

`string` Formatted number.

## Files

- [my-calendar-templates.php:1043](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L1043)
```php
apply_filters( 'mc_phone_format', wp_unslash( $location->location_phone ), 'phone' )
```

- [my-calendar-templates.php:1054](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L1054)
```php
apply_filters( 'mc_phone_format', wp_unslash( $location->location_phone2 ), 'phone2' )
```



[← All Hooks](Hooks)
