
Filter how many months to show in list views.

## Auto-generated Example

```php
add_filter(
   'mc_show_months',
    function(
        {int} $show_months,
        {array} $args
    ) {
        // Your code here.
        return $show_months;
    },
    10,
    2
);
```

## Parameters

- *`{int}`* `$show_months` Number of months to show at once.
- *`{array}`* `$args` Current view arguments.

## Returns

`{int}` 

## Files

- [src/my-calendar-output.php:1932](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L1932)
```php
apply_filters( 'mc_show_months', mc_get_option( 'show_months' ), $args )
```



[← All Hooks](Hooks)
