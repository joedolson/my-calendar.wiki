
Filter data before inserting a new category.

## Auto-generated Example

```php
add_filter(
   'mc_pre_add_category',
    function(
        {array} $add,
        {array} $category
    ) {
        // Your code here.
        return $add;
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$add` Data to be inserted.
- *`{array}`* `$category` Category data passed to insert function.

## Returns

`{array}` 

## Files

- [src/my-calendar-categories.php:403](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-categories.php#L403)
```php
apply_filters( 'mc_pre_add_category', $add, $category )
```



[← All Hooks](Hooks)
