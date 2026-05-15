## Auto-generated Example

```php
add_action(
   'get_template_part_*',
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

- [src/includes/class-gamajo-template-loader.php:112](https://github.com/joedolson/my-calendar/blob/master/src/includes/class-gamajo-template-loader.php#L112)
```php
do_action( 'get_template_part_' . $slug, $slug, $name )
```



[← All Hooks](Hooks)
