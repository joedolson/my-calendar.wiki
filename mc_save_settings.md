
Run when settings are saved. Default ''. First argument is a remnant from when this was a filter.

## Auto-generated Example

```php
add_action(
   'mc_save_settings',
    function(
        string $message,
        array $post
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`string`* `$message` Message after updating settings sent to `mc_show_notice()`.
- *`array`* `$post` Sanitized POST global.

## Files

- [my-calendar-settings.php:712](https://github.com/joedolson/my-calendar/blob/master/my-calendar-settings.php#L712)
```php
do_action( 'mc_save_settings', '', $post )
```



[← All Hooks](Hooks)
