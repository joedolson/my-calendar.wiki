
Filter My Calendar admin notices.

## Auto-generated Example

```php
add_filter(
   'mc_filter_*',
    function(
        string $message = null,
        string|bool $code = null
    ) {
        // Your code here.
        return null;
    }
);
```

## Parameters

- *`string`* `$message` Message to print.
- *`string|bool`* `$code` Message code.

## Files

- [includes/general-utilities.php:477](https://github.com/joedolson/my-calendar/blob/master/includes/general-utilities.php#L477)
```php
apply_filters( 'mc_filter_' . $type, $message, $code )
```



[← All Hooks](Hooks)
