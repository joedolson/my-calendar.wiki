
Change whether list format removes dates with no events.

## Auto-generated Example

```php
add_filter(
   'mc_all_list_dates',
    function(
        bool $show_all,
        array $args
    ) {
        // Your code here.
        return $show_all;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$show_all` `true` to show all dates in list format.
- *`array`* `$args` Array of view arguments.

## Returns

`bool` 

## Files

- [my-calendar-output.php:2205](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L2205)
```php
apply_filters( 'mc_all_list_dates', false, $args )
```



[← All Hooks](Hooks)
