
Execute action after category editor form prints to screen.

## Auto-generated Example

```php
add_action(
   'mc_post_category_form',
    function(
        {object} $cur_cat,
        $string_view_type_of_view
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`{object}`* `$cur_cat` Current category object.
- `$string_view_type_of_view` Other variable names: `$view`

## Files

- [src/my-calendar-categories.php:578](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-categories.php#L578)
```php
do_action( 'mc_post_category_form', $cur_cat, $view )
```



[← All Hooks](Hooks)
