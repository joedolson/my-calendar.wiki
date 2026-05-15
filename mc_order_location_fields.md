
Filter available custom fields & set display order.

## Auto-generated Example

```php
add_filter(
   'mc_order_location_fields',
    function(
        {array} $fields,
        {string}
    ) {
        // Your code here.
        return $fields;
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$fields` Array of custom fields data.
- `{string}` $context Whether we're currently editing a location or an event. Other variable names: `$context`

## Returns

`{array}` 

## Files

- [src/my-calendar-locations.php:1277](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-locations.php#L1277)
```php
apply_filters( 'mc_order_location_fields', $fields, $context )
```



[← All Hooks](Hooks)
