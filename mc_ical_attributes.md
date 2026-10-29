
Filter calendar arguments for iCal output.

## Auto-generated Example

```php
add_filter(
   'mc_ical_attributes',
    function(
        array $args,
        array $get
    ) {
        // Your code here.
        return $args;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$args` Array of calendar query args.
- *`array`* `$get` GET parameters, sanitized.

## Returns

`array` 

## Files

- [my-calendar-api.php:358](https://github.com/joedolson/my-calendar/blob/master/my-calendar-api.php#L358)
```php
apply_filters( 'mc_ical_attributes', $args, $get )
```



[← All Hooks](Hooks)
