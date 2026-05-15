
Filter the array of icons available to My Calendar categories.

## Auto-generated Example

```php
add_filter(
   'mc_get_core_icons',
    function( {array} Array ) {
        // Your code here.
        return Array;
    }
);
```

## Parameters

- *`{array}`* `Array` of icons where the key is the filename and the value is the SVG icon code.

## Files

- [src/includes/category-icons.php:1943](https://github.com/joedolson/my-calendar/blob/master/src/includes/category-icons.php#L1943)
```php
apply_filters( 'mc_get_core_icons', $icons )
```



[← All Hooks](Hooks)
