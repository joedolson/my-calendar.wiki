
Filter calendar arguments for iCal output.

## Auto-generated Example

```php
add_filter(
   'mc_ical_attributes',
    function(
        {array} $args,
        {array} $get
    ) {
        // Your code here.
        return $args;
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$args` Array of calendar query args.
- *`{array}`* `$get` GET parameters, sanitized.

## Returns

`{array}` 

## Files

- [src/my-calendar-api.php:352](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-api.php#L352)
```php
apply_filters( 'mc_ical_attributes', $args, map_deep( $_GET, 'sanitize_text_field' ) )
```



[← All Hooks](Hooks)
