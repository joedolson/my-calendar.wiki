
Filter whether email notifications should be sent.

## Auto-generated Example

```php
add_filter(
   'mc_send_notification',
    function(
        {bool} $send_email,
        {array} $details
    ) {
        // Your code here.
        return $send_email;
    },
    10,
    2
);
```

## Parameters

- *`{bool}`* `$send_email` Boolean equivalent of value of event email setting.
- *`{array}`* `$details` Event details for notifications.

## Returns

`{bool}` 

## Files

- [src/my-calendar-core.php:1563](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-core.php#L1563)
```php
apply_filters( 'mc_send_notification', $send_email_option, $details )
```



[← All Hooks](Hooks)
