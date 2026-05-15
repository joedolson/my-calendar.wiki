
Execute a custom debug action during an mc_debug call. Runs if MC_DEBUG_METHOD is not 'email'.

## Auto-generated Example

```php
add_action(
   'mc_debug',
    function(
        {string} $subject,
        {string} $body
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$subject` Subject line of email debugging message.
- *`{string}`* `$body` Body of email debugging message.

## Files

- [src/includes/general-utilities.php:390](https://github.com/joedolson/my-calendar/blob/master/src/includes/general-utilities.php#L390)
```php
do_action( 'mc_debug', $subject, $body )
```



[← All Hooks](Hooks)
