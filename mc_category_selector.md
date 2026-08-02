
Filter the HTML for the category filter dropdown in navigation elements.

## Auto-generated Example

```php
add_filter(
   'mc_category_selector',
    function(
        string $toggle,
        array $categories
    ) {
        // Your code here.
        return $toggle;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$toggle` HTML output for control.
- *`array`* `$categories` Available categories.

## Returns

`string` 

## Files

- [my-calendar-navigation.php:952](https://github.com/joedolson/my-calendar/blob/master/my-calendar-navigation.php#L952)
```php
apply_filters( 'mc_category_selector', $output, $categories )
```



[← All Hooks](Hooks)
