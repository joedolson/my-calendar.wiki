## Auto-generated Example

```php
add_action(
   '_get_template_part_*',
    function(
        $slug = null,
        $name = null
    ) {
        // Your code here.
    }
);
```

## Parameters

- `$slug`
- `$name`

## Files

- [src/includes/class-gamajo-template-loader.php:113](https://github.com/joedolson/my-calendar/blob/master/src/includes/class-gamajo-template-loader.php#L113)
```php
do_action( $this->filter_prefix . '_get_template_part_' . $slug, $slug, $name )
```



[← All Hooks](Hooks)
