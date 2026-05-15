
Filter calendar view attributes.

## Auto-generated Example

```php
add_filter(
   'mc_calendar_attributes',
    function(
        {array} $query,
        {array} $params
    ) {
        // Your code here.
        return $query;
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$query` Current view arguments.
- *`{array}`* `$params` Shortcode parameters passed to view.

## Returns

`{array}` 

## Files

- [src/my-calendar-output.php:2062](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L2062)
```php
apply_filters( 'mc_calendar_attributes', $query, $params )
```



[← All Hooks](Hooks)
