
Modify the arguments used to generate today's events.

## Auto-generated Example

```php
add_filter(
   'mc_today_attributes',
    function(
        {array} $args,
        {array}
    ) {
        // Your code here.
        return $args;
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$args` All arguments used to generate this list.
- `{array}` $params Subset of parameters used to generate this list's ID hash. Other variable names: `$params`

## Returns

`{array}` Array of event listing arguments.

## Files

- [src/my-calendar-widgets.php:755](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-widgets.php#L755)
```php
apply_filters( 'mc_today_attributes', $args, $params )
```



[← All Hooks](Hooks)
