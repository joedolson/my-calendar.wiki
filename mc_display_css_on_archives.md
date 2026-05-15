
Filter whether My Calendar styles should be displayed on archive pages. Default 'true'.

## Auto-generated Example

```php
add_filter(
   'mc_display_css_on_archives',
    function(
        bool {bool},
        {WP_Query} $wp_query
    ) {
        // Your code here.
        return {bool};
    },
    10,
    2
);
```

## Parameters

- *`bool`* `{bool}` $default 'true' to display. Other variable names: `$true`
- *`{WP_Query}`* `$wp_query` WP Query.

## Returns

`{bool}` 

## Files

- [src/my-calendar-core.php:313](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-core.php#L313)
```php
apply_filters( 'mc_display_css_on_archives', true, $wp_query )
```



[← All Hooks](Hooks)
