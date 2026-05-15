
Filter returned results when searching locations.

## Auto-generated Example

```php
add_filter(
   'mc_filter_location_results',
    function(
        {array} $results,
        {array} $args
    ) {
        // Your code here.
        return $results;
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$results` Array of IDs or objects.
- *`{array}`* `$args` Query arguments.

## Returns

`{array}` 

## Files

- [src/my-calendar-locations.php:1434](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-locations.php#L1434)
```php
apply_filters( 'mc_filter_location_results', $results, $args )
```



[← All Hooks](Hooks)
