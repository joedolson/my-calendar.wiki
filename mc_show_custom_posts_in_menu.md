
Should My Calendar post types be shown in admin menus. Default false.

## Auto-generated Example

```php
add_filter(
   'mc_show_custom_posts_in_menu',
    function( {bool} $show ) {
        // Your code here.
        return $show;
    }
);
```

## Parameters

- *`{bool}`* `$show` True to show in menus.

## Returns

`{bool}` 

## Files

- [src/includes/post-types.php:90](https://github.com/joedolson/my-calendar/blob/master/src/includes/post-types.php#L90)
```php
apply_filters( 'mc_show_custom_posts_in_menu', false )
```



[← All Hooks](Hooks)
