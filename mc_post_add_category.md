
Execute action after inserting a new category into the My Calendar database.

## Auto-generated Example

```php
add_action(
   'mc_post_add_category',
    function(
        {array} $add,
        {int} $cat_id,
        {string} $category
    ) {
        // Your code here.
    },
    10,
    3
);
```

## Parameters

- *`{array}`* `$add` Category data array used for DB insert.
- *`{int}`* `$cat_id` ID of new category.
- *`{string}`* `$category` Original array sent to function.

## Files

- [src/my-calendar-categories.php:415](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-categories.php#L415)
```php
do_action( 'mc_post_add_category', $add, $cat_id, $category )
```



[← All Hooks](Hooks)
