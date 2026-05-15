
Filter which categories are considered private.

## Auto-generated Example

```php
add_filter(
   'mc_private_categories',
    function( {array} $categories ) {
        // Your code here.
        return $categories;
    }
);
```

## Parameters

- *`{array}`* `$categories` Array of category objects.

## Returns

`{array}` 

## Files

- [src/my-calendar-categories.php:137](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-categories.php#L137)
```php
apply_filters( 'mc_private_categories', $categories )
```



[← All Hooks](Hooks)
