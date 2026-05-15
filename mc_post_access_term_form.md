
Execute action after access term editor form prints to screen.

## Auto-generated Example

```php
add_action(
   'mc_post_access_term_form',
    function(
        object $cur_cat,
        $string_view_type_of_view
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`object`* `$cur_cat` Current access term object.
- `$string_view_type_of_view` Other variable names: `$view`

## Files

- [src/my-calendar-access-terms.php:274](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-access-terms.php#L274)
```php
do_action( 'mc_post_access_term_form', $current, $view )
```



[← All Hooks](Hooks)
