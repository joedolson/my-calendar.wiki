
Filter the categories available in a category selection interface.

## Auto-generated Example

```php
add_filter(
   'mc_category_list',
    function(
        array $cats,
        object|false|int|null|array $data
    ) {
        // Your code here.
        return $cats;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$cats` Array of categories.
- *`object|false|int|null|array`* `$data` object with event_category value, empty value, or a category ID.

## Returns

`array` 

## Files

- [my-calendar-categories.php:1102](https://github.com/joedolson/my-calendar/blob/master/my-calendar-categories.php#L1102)
```php
apply_filters( 'mc_category_list', $cats, $data )
```



[← All Hooks](Hooks)
