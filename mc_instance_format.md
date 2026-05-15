
Filter recurring event instance database format array.

## Auto-generated Example

```php
add_filter(
   'mc_instance_format',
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

- *`{array}`* `$format` Array of placeholder formats in insert query.
- *`{string}`* `$begin` Beginning date.
- *`{array}`* `$instances` Original instances.

## Returns

`{array}` 

## Files

- [src/my-calendar-event-editor.php:3765](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L3765)
```php
apply_filters( 'mc_instance_format', $format, $begin, $instances )
```



[← All Hooks](Hooks)
