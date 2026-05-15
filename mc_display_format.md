
Filter the display format.

## Auto-generated Example

```php
add_filter(
   'mc_display_format',
    function(
        {string},
        {array} $args
    ) {
        // Your code here.
        return {string};
    },
    10,
    2
);
```

## Parameters

- `{string}` $format Current view format. E.g. 'calendar', 'list', 'card' or 'mini'. Other variable names: `$format`
- *`{array}`* `$args` Calendar view arguments.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:1697](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L1697)
```php
apply_filters( 'mc_display_format', $format, $args )
```



[← All Hooks](Hooks)
