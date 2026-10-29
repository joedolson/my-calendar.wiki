
Should the number of the week (1-52) appear in the calendar grid.

## Auto-generated Example

```php
add_filter(
   'mc_show_week_number',
    function(
        bool $show,
        array $params
    ) {
        // Your code here.
        return $show;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$show` `true` to add a column with the week number.
- *`array`* `$params` Calendar view arguments.

## Returns

`bool` 

## Files

- [my-calendar-output.php:1801](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L1801)
```php
apply_filters( 'mc_show_week_number', false, $params )
```

- [my-calendar-output.php:2662](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L2662)
```php
apply_filters( 'mc_show_week_number', false, $args )
```



[← All Hooks](Hooks)
