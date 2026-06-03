
Filter the index of icons available to My Calendar categories.

## Auto-generated Example

```php
add_filter(
   'mc_get_core_icon_index',
    function( array $icons ) {
        // Your code here.
        return $icons;
    }
);
```

## Parameters

- *`array`* `$icons` Array of icons where the key is the filename and the value is a text description used for search.

## Files

- [includes/category-icons.php:979](https://github.com/joedolson/my-calendar/blob/master/includes/category-icons.php#L979)
```php
apply_filters( 'mc_get_core_icon_index', $icons )
```



[← All Hooks](Hooks)
