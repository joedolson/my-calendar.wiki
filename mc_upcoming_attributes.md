
Modify the arguments used to generate upcoming events.

## Auto-generated Example

```php
add_filter(
   'mc_upcoming_attributes',
    function(
        {array} $query,
        {array}
    ) {
        // Your code here.
        return $query;
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$query` All arguments used to generate this list.
- `{array}` $args Subset of parameters used to generate this list's ID hash. Other variable names: `$args`

## Returns

`{array}` Array of event listing arguments.

## Files

- [src/my-calendar-widgets.php:147](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-widgets.php#L147)
```php
apply_filters( 'mc_upcoming_attributes', $query, $args )
```



[← All Hooks](Hooks)
