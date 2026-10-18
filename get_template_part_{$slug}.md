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

- [includes/class-gamajo-template-loader.php:116](https://github.com/joedolson/my-calendar/blob/master/includes/class-gamajo-template-loader.php#L116)
```php
do_action( 'get_template_part_' . $slug, $slug, $name )
```



[← All Hooks](Hooks)
