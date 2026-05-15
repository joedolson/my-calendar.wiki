
Filter event notification email body.

## Auto-generated Example

```php
add_filter(
   'mc_event_mail_body',
    function(
        {string} $body,
        {array} $details
    ) {
        // Your code here.
        return $body;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$body` Email body.
- *`{array}`* `$details` Array of details passed to email function.

## Returns

`{string}` 

## Files

- [src/my-calendar-core.php:1644](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-core.php#L1644)
```php
apply_filters( 'mc_event_mail_body', mc_get_option( 'event_mail_message' ), $details )
```



[← All Hooks](Hooks)
