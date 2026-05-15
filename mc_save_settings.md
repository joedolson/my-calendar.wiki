
Run when settings are saved. Default ''.

## Auto-generated Example

```php
add_action(
   'mc_save_settings',
    function(
        {string} Message,
        {array} $post
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `Message` after updating settings sent to `mc_show_notice()`.
- *`{array}`* `$post` Sanitized POST global.

## Files

- [src/my-calendar-settings.php:678](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-settings.php#L678)
```php
do_action( 'mc_save_settings', '', $post )
```



[← All Hooks](Hooks)
