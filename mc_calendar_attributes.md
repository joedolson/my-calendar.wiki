
Filter calendar view attributes.

## Auto-generated Example

```php
add_filter(
   'mc_calendar_attributes',
    function(
        array $query,
        array $params
    ) {
        // Your code here.
        return $query;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$query` Current view arguments.
- *`array`* `$params` Shortcode parameters passed to view.

## Returns

`array` 

## Files

- [my-calendar-output.php:2217](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L2217)
```php
apply_filters( 'mc_calendar_attributes', $query, $params )
```



[← All Hooks](Hooks)
