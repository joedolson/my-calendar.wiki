
Filter the order in which navigation elements are shown at the bottom of the calendar.

## Auto-generated Example

```php
add_filter(
   'mc_footer_navigation',
    function(
        array $mc_bottomorder,
        array $used,
        array $params
    ) {
        // Your code here.
        return $mc_bottomorder;
    },
    10,
    3
);
```

## Parameters

- *`array`* `$mc_bottomorder` Array of navigation elements.
- *`array`* `$used` Array of all navigation elements in use for this view.
- *`array`* `$params` Current calendar view parameters.

## Files

- [my-calendar-navigation.php:119](https://github.com/joedolson/my-calendar/blob/master/my-calendar-navigation.php#L119)
```php
apply_filters( 'mc_footer_navigation', $mc_bottomorder, $used, $params )
```



[← All Hooks](Hooks)
