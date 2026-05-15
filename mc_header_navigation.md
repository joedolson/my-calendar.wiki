
Filter the order in which navigation elements are shown on the top of the calendar.

Insert custom navigation elements by adding a value into the array with a callable function as a value.
E.g. `my_custom_nav`, that expects the $params array as an argument.

## Auto-generated Example

```php
add_filter(
   'mc_header_navigation',
    function(
        array $mc_toporder,
        array $used,
        array $params
    ) {
        // Your code here.
        return $mc_toporder;
    },
    10,
    3
);
```

## Parameters

- *`array`* `$mc_toporder` Array of navigation elements.
- *`array`* `$used` Array of all navigation elements in use for this view.
- *`array`* `$params` Current calendar view parameters.

## Files

- [src/my-calendar-navigation.php:95](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-navigation.php#L95)
```php
apply_filters( 'mc_header_navigation', $mc_toporder, $used, $params )
```



[← All Hooks](Hooks)
