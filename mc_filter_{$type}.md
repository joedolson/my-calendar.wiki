
Filter My Calendar admin notices.

## Auto-generated Example

```php
add_filter(
   'mc_filter_*',
    function(
        {string} $message = null,
        {boolean|string} $code = null
    ) {
        // Your code here.
        return null;
    }
);
```

## Parameters

- *`{string}`* `$message` Message to print.
- *`{boolean|string}`* `$code` Message code.

## Returns

`{string}` 

## Files

- [src/includes/general-utilities.php:504](https://github.com/joedolson/my-calendar/blob/master/src/includes/general-utilities.php#L504)
```php
apply_filters( 'mc_filter_' . $type, $message, $code )
```



[← All Hooks](Hooks)
