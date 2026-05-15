
Filter the index of icons available to My Calendar categories.

## Auto-generated Example

```php
add_filter(
   'mc_get_core_icon_index',
    function( {array} Array ) {
        // Your code here.
        return Array;
    }
);
```

## Parameters

- *`{array}`* `Array` of icons where the key is the filename and the value is a text description used for search.

## Files

- [src/includes/category-icons.php:978](https://github.com/joedolson/my-calendar/blob/master/src/includes/category-icons.php#L978)
```php
apply_filters( 'mc_get_core_icon_index', $icons )
```



[← All Hooks](Hooks)
