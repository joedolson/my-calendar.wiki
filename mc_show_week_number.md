
Should the number of the week (1-52) appear in the calendar grid.

## Auto-generated Example

```php
add_filter(
   'mc_show_week_number',
    function(
        {bool} $show,
        {array} $params
    ) {
        // Your code here.
        return $show;
    },
    10,
    2
);
```

## Parameters

- *`{bool}`* `$show` `true` to add a column with the week number.
- *`{array}`* `$params` Calendar view arguments.

## Returns

`{bool}` 

## Files

- [src/my-calendar-output.php:1794](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L1794)
```php
apply_filters( 'mc_show_week_number', false, $params )
```

- [src/my-calendar-output.php:2504](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L2504)
```php
apply_filters( 'mc_show_week_number', false, $args )
```



[← All Hooks](Hooks)
