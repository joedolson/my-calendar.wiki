
Filter event notification email bcc headers.

## Auto-generated Example

```php
add_filter(
   'mc_event_mail_bcc',
    function(
        {string} $bcc,
        {array} $details
    ) {
        // Your code here.
        return $bcc;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$bcc` Comma separated list of emails for BCC.
- *`{array}`* `$details` Array of details passed to email function.

## Returns

`{string}` 

## Files

- [src/my-calendar-core.php:1602](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-core.php#L1602)
```php
apply_filters( 'mc_event_mail_bcc', mc_get_option( 'event_mail_bcc' ), $details )
```



[← All Hooks](Hooks)
