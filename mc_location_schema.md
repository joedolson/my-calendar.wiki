
Filter array used to generate location schema. See https://schema.org/location.

## Auto-generated Example

```php
add_filter(
   'mc_location_schema',
    function(
        {array} $schema,
        {object} $location
    ) {
        // Your code here.
        return $schema;
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$schema` Schema data for an event venue.
- *`{object}`* `$location` My Calendar location object.

## Returns

`array` 

## Files

- [src/my-calendar-templates.php:2017](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L2017)
```php
apply_filters( 'mc_location_schema', $schema, $location )
```



[← All Hooks](Hooks)
