
Filter recurring event instance data array.

## Auto-generated Example

```php
add_filter(
   'mc_instance_data',
    function(
        {array} $format,
        {string} $begin,
        {array} $instances
    ) {
        // Your code here.
        return $format;
    },
    10,
    3
);
```

## Parameters

- *`{array}`* `$format` Array of data passed to insert query.
- *`{string}`* `$begin` Beginning date.
- *`{array}`* `$instances` Original instances.

## Returns

`{array}` 

## Files

- [src/my-calendar-event-editor.php:3753](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L3753)
```php
apply_filters( 'mc_instance_data', $data, $begin, $instances )
```



[← All Hooks](Hooks)
