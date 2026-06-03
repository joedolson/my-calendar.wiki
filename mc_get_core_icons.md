
Filter the array of icons available to My Calendar categories.

## Auto-generated Example

```php
add_filter(
   'mc_get_core_icons',
    function( array $icons ) {
        // Your code here.
        return $icons;
    }
);
```

## Parameters

- *`array`* `$icons` Array of icons where the key is the filename and the value is the SVG icon code.

## Files

- [includes/category-icons.php:1944](https://github.com/joedolson/my-calendar/blob/master/includes/category-icons.php#L1944)
```php
apply_filters( 'mc_get_core_icons', $icons )
```



[← All Hooks](Hooks)
