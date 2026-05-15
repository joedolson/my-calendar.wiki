
Filter event notification email subject.

## Auto-generated Example

```php
add_filter(
   'mc_event_mail_subject',
    function(
        {string} $subject,
        {array} $details
    ) {
        // Your code here.
        return $subject;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$subject` Email subject.
- *`{array}`* `$details` Array of details passed to email function.

## Returns

`{string}` 

## Files

- [src/my-calendar-core.php:1633](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-core.php#L1633)
```php
apply_filters( 'mc_event_mail_subject', mc_get_option( 'event_mail_subject' ), $details )
```



[← All Hooks](Hooks)
