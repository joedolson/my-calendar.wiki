
Filter the days of the week as used for column headings in grid format.

## Auto-generated Example

```php
add_filter(
   'mc_get_week_days',
    function(
        array $return,
        array $params
    ) {
        // Your code here.
        return $return;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$return` Array of full names and abbreviations.
- *`array`* `$params` Array of parameters for this calendar view.

## Files

- [includes/date-utilities.php:613](https://github.com/joedolson/my-calendar/blob/master/includes/date-utilities.php#L613)
```php
apply_filters( 'mc_get_week_days', $return, $params )
```



[← All Hooks](Hooks)
