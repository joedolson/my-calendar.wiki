
Filter the HTML for the category filter dropdown in navigation elements.

## Auto-generated Example

```php
add_filter(
   'mc_category_selector',
    function(
        {string} $toggle,
        {array} $categories
    ) {
        // Your code here.
        return $toggle;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$toggle` HTML output for control.
- *`{array}`* `$categories` Available categories.

## Returns

`{string}` 

## Files

- [src/my-calendar-navigation.php:939](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-navigation.php#L939)
```php
apply_filters( 'mc_category_selector', $output, $categories )
```



[← All Hooks](Hooks)
