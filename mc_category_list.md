
Filter the categories available in a category selection interface.

## Auto-generated Example

```php
add_filter(
   'mc_category_list',
    function(
        {array} $cats,
        {object} $data
    ) {
        // Your code here.
        return $cats;
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$cats` Array of categories.
- *`{object}`* `$data` An object with selected category data.

## Returns

`{array}` 

## Files

- [src/my-calendar-categories.php:1086](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-categories.php#L1086)
```php
apply_filters( 'mc_category_list', $cats, $data )
```



[← All Hooks](Hooks)
