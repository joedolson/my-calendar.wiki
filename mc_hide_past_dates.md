
Filter whether past dates are hidden in the initial list view. Dates are only hidden when no date parameters are set in the URL.

## Auto-generated Example

```php
add_filter(
   'mc_hide_past_dates',
    function(
        bool $hide_past_dates,
        array $params
    ) {
        // Your code here.
        return $hide_past_dates;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$hide_past_dates` Whether to hide past dates.
- *`array`* `$params` Current view parameters.

## Files

- [my-calendar-output.php:2263](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L2263)
```php
apply_filters( 'mc_hide_past_dates', $hide_past_dates, $params )
```



[← All Hooks](Hooks)
