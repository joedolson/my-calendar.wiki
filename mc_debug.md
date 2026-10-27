
Execute a custom debug action during an mc_debug call.

## Auto-generated Example

```php
add_action(
   'mc_debug',
    function(
        string $subject,
        string $body
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`string`* `$subject` Subject line of email debugging message.
- *`string`* `$body` Body of email debugging message.

## Files

- [includes/deprecated.php:219](https://github.com/joedolson/my-calendar/blob/master/includes/deprecated.php#L219)
```php
do_action( 'mc_debug', $subject, $body )
```



[← All Hooks](Hooks)
